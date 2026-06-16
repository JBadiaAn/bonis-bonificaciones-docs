# `bonificaciones.runner`

> **Status 2026-06-10:** full-employee processing restored. The single-user TEST FILTER was **bypassed** at 09:00 (`employee` reconnected directly to `merge user-month`; the `TEST FILTER (single user)` node remains on the canvas as an **orphan** with no incoming edge — safe to delete). Note the filter never actually matched its target: joan.badia carries benefits tag 44, which the old `benefits_ss.id = 2` employee filter excluded before the email comparison could run. Three fixes landed the same day: the infinite-loop root cause (`Limit3`), the `benefits_ss` filter expansion, and (in [run](run.md)) the edit-failure upload fallback — see *Notes & gotchas*.

Webhook-triggered front-end that sits in front of [`bonificaciones.run`](run.md). A human (or automated caller) fires the webhook with a month and year; this workflow expands it into one `run` invocation per eligible employee, manages the Google Sheets "dashboard" tracking run status, and then fires [`bonificaciones.outreach`](outreach.md) once the month is marked OK.

> **README correction:** `README.md` currently states that `bonificaciones.run` is the only direct entrypoint. `bonificaciones.runner` is the actual HTTP entry point for batch executions. `run` still accepts direct `executeWorkflowTrigger` calls (e.g., single-employee reruns), but the normal batch path goes through this workflow.

| Field | Value |
|---|---|
| Workflow id | `OMPvQVLSQLh1YDhi` |
| n8n instance | flows1.basetis.com |
| Active | yes |
| Node count | 63 (incl. sticky notes; includes `Limit3`, `Schedule Trigger`, `cron query`, `log error row`, and the orphaned TEST FILTER node) |
| Triggers | `n8n-nodes-base.webhook` — HTTP GET on path `bonificaciones` — **and** `n8n-nodes-base.scheduleTrigger` — cron `0 7 10 * *` (added 2026-06-10; the day-12 self-heal pass was removed the same day per user decision) |
| Credentials | `odooApi` (`ieMSoXbrnEcYpgHm`), `googleDriveOAuth2Api` (`sNNtRUMJ1e7lA1vA`), `googleSheetsOAuth2Api` (`Qw7YEXqXjNutXTEQ`), `gmailOAuth2` (`fSiqhTVfG7VmxglY`) |
| Callers | Human / cron via HTTP GET |
| Callees | [`bonificaciones.run`](run.md) (`fjdl00exMzxV0olZ`) — one call per employee, inside loop; [`bonificaciones.outreach`](outreach.md) (`mhyJyITzDaXlH5q5`) — fire-and-forget after month marked OK |

---

## Inputs (webhook payload shape)

The webhook listens on **GET** `/webhook/bonificaciones`. It reads query-string parameters only — no body is expected.

| Query param | Type | Notes |
|---|---|---|
| `month` | number (1–12) | Month to process. Validated by `check query`. |
| `year` | number | Full year (e.g. 2026). If `year <= 0` or absent, defaults to `$today.year`. |

The webhook has `ignoreBots: true` and `noResponseBody: true` set — callers receive an empty 200 immediately; all work happens asynchronously.

Example invocation:
```
GET https://flows1.basetis.com/webhook/bonificaciones?month=5&year=2026
```

> The webhook has `ignoreBots: true` — plain `curl` gets HTTP 403. Use a browser, or a browser User-Agent.

### Scheduled entry (added 2026-06-10)

A second trigger runs the same pipeline on a cron: **07:00 on day 10 of each month, single pass** (a day-12 self-heal pass existed briefly on 2026-06-10 and was removed the same day per user decision). `Schedule Trigger` → `cron query` (Set) synthesizes the webhook's shape: `query.month` / `query.year` = `$today.minus({months: 2})` — on July 10 it processes May; Luxon handles the year boundary (January − 2 = November of the previous year). **Consequence of single-pass:** transient per-employee failures (Odoo load spikes etc.) are NOT retried automatically — they land as `ERROR-` rows in the month sheet and need a manual webhook relaunch (cheap: resume-mode skips cached-OK attachments).

---

## High-level flow

```
webhook (GET /webhook/bonificaciones?month=&year=)
  │
  ▼
check query (month ∈ [0,12]?)
  ├─ false ──► Stop and Error ("Invalid input")
  └─ true  ──► (parallel)
               ├─► year-month (set month/year from query)
               │       │
               │       ├─► search sheet  ─► exists (runner sheet in Drive?)
               │       │       ├─ true  ──► sheet_runner_id
               │       │       └─ false ──► merge month-sheet1 ──► create ──► set columns ──► columns ──► sheet_id1 ──► move ──► sheet_runner_id
               │       │                                                     │
               │       │                                                     └─ sheet_id1 ──► move ──► sheet_runner_id
               │       │
               │       ├─► merge month-sheet (input 1, year-month side)
               │       └─► merge month-sheet1 (input 1, for new-sheet branch)
               │
               └─► employee (Odoo: all bonificaciones-eligible employees)
                       │
                       └─► merge user-month (combineAll employee × month/year)
                                 │
                         (after sheet_runner_id resolves via merge month-sheet)
                                 │
                                 ├─► out user-month3 (input 1: full employee list)
                                 ▼
                         Limit3 (keep 1 item — added 2026-06-10, see gotchas)
                                 │
                                 ▼
                         search month sheet (Drive: find month Sheets file)
                           ├─ exists ──► sheet_id (set id)
                           └─ not exists ──► create month sheet ──► move1 ──► sheet_id
                                                 │
                                                 ▼
                                         out user-month3 (combineAll: employee-list × sheet_id)
                                                 │
                                         ┌───────┴──────────────┐
                                         ▼                      ▼
                                    Limit1               Loop Over Items
                                    (1 item)                   │
                                        │               (batch=default)
                                        ▼               ┌──────┴─────────┐
                                  update status         │ loop output    │
                                  ("Running" on         │   (done, 0)    ▼
                                  runner sheet)         │    out user-month2
                                                        │    (chooseBranch 2)
                                                        │    (carry employee ctx)
                                                        │                │
                                                        │                ▼
                                                        │          out user-month
                                                        │          (chooseBranch 2)
                                                        │                │
                                                        │                ▼
                                                        │    get attachments by user-month
                                                        │    (data table query by user/month/year)
                                                        │                │
                                                        │                ▼
                                                        │           any KO?
                                                        │    (filter status === false)
                                                        │                │ (KO rows only)
                                                        │                ▼
                                                        │         Send a message [DISABLED]
                                                        │                │
                                                        │                ▼
                                                        │              end
                                                        │
                                         per-employee: ─┤
                                                        ▼
                                                 run (executeWorkflow →
                                                 bonificaciones.run,
                                                 waitForSubWorkflow: true)
                                                 onError: continueErrorOutput
                                                        │
                                          (success)     │ (error)
                                          ▼             │
                                    Search files        │
                                    and folders         │
                                          │             │
                                          ▼             │
                                        Merge   ◄───────┘
                                    (combineByPosition)
                                          │
                                          ▼
                                      map columns
                                          │
                                          ▼
                                       exists2
                                  (sheet id != null?)
                                  ├─ true  ──► update (appendOrUpdate month sheet)
                                  │                │
                                  │                └─► Loop Over Items (next employee)
                                  └─ false ──► Loop Over Items (next employee, skip sheet write)
                                                        │
                                                  (after all employees)
                                                        │
                                                        ▼
                                                  out user-month2 (output 0)
                                                        │
                                                        ▼
                                                   Limit2 (1 item)
                                                        │
                                                        ▼
                                                  update status2
                                                  ("OK" on runner sheet)
                                                        │
                                                        ▼
                                                notify (outreach)
                                                (executeWorkflow →
                                                bonificaciones.outreach,
                                                waitForSubWorkflow: false)
                                                onError: continueRegularOutput
                                                        │
                                                       [END — no downstream successor]
```

---

## Step-by-step logic

### Region 1: GET DATA — webhook validation + month extraction

| Node | Action |
|---|---|
| `webhook` | Listens for GET `/webhook/bonificaciones`. Fires on any HTTP GET; bots are rejected. Responds with no body (fire-and-forget). |
| `check query` | IF `Number($json.query.month) >= 0 AND Number($json.query.month) <= 12`. False branch goes to `Stop and Error` ("Invalid input"). Note: `>= 0` means month 0 is accepted by the validation (not `>= 1`). |
| `year-month` | Sets `month = Number(query.month)` and `year = query.year > 0 ? query.year : $today.year`. |

### Region 2: SHEETS INFO/PREPARE — runner Google Sheet setup

On each run, the workflow finds (or creates) a **runner tracking spreadsheet** named `Bonificaciones_Evidencias_runner` in Drive folder `<DRIVE_TRACKING_FOLDER>`.

| Node | Action |
|---|---|
| `search sheet` | Drive `fileFolder.getAll` searching for `Bonificaciones_Evidencias_runner` in the fixed folder. |
| `exists` | IF `$json` is not empty (string notEmpty check). True = sheet found. |
| `merge month-sheet1` (false branch) | CombineAll — pairs the search result with `year-month` data. |
| `create` | Create a new Google Spreadsheet named `Bonificaciones_Evidencias_runner`. Also feeds `sheet_id1` and `set columns`. |
| `set columns` → `columns` | Appends the header row (`month`, `year`, `status`, `sheet`, `webhook`, `last_update`) to the newly created spreadsheet. |
| `sheet_id1` | `chooseBranch` input 2 — passes `create` output. |
| `move` | Moves the newly created spreadsheet to folder `<DRIVE_TRACKING_FOLDER>`. |
| `sheet_runner_id` | Set node — extracts `id` from the Drive file into `sheet_runner_id`. This is the runner-level spreadsheet id (one per deployment, not per run). |

The existing-sheet branch (`exists` → true) skips straight to `sheet_runner_id` with the found file's id.

### Region 3: GET EMPLOYEE DATA — employee list × month/year merge

| Node | Action |
|---|---|
| `employee` | Odoo `hr.employee.getAll` with filters `benefits_ss.id in [2, 41, 42, 43, 44]` AND `active = true` (expanded 2026-06-10; value is the expression `={{ [2, 41, 42, 43, 44] }}` with operator `in`). Id 2 = "Bonificació I+D"; 41/42/44 = three duplicate "Bonificació I+D+i" tags; 43 = "Bonificació I+D+I" typo variant — all live in `basetis.options.list.values` and all are in active use (~205 eligible employees total, was ~107). Returns `id`, `work_email`. `alwaysOutputData: true`, `retryOnFail: true`. |
| `TEST FILTER (single user)` | **ORPHANED** since 2026-06-10 — no incoming edge (`employee` connects directly to `merge user-month`); only its stale outgoing edge remains. Safe to delete together with its sticky note. Historical note: while wired (2026-05-22 → 2026-06-10) it never matched, because joan.badia carries benefits tag 44 and the then-current `benefits_ss.id = 2` filter excluded him upstream. |
| `merge month-sheet` | `combineByPosition` — pairs `sheet_runner_id` output with `year-month` output (input 1). This joins the runner spreadsheet id with the month context. |
| `merge user-month` | `combineAll` — cross-product of all employees with the month/year/sheet context. Each output item = one employee for the month. |

### Region 4: GET SHEET — month-level evidence spreadsheet setup

For each run, the workflow also finds or creates a **per-month evidence spreadsheet** named `Bonificaciones_Evidencias_<year>_<MM>` in the same Drive folder.

| Node | Action |
|---|---|
| `Limit3` | **Added 2026-06-10.** Keep-first-1 Limit between `merge user-month` and `search month sheet`. Without it, the Drive search ran once per employee item (107 identical sheet results), and `out user-month3`'s combineAll produced a 107 × 107 = 11,449-item loop list — the infinite-user-loop bug. With it, the sheet branch contributes exactly 1 item and the loop list equals the employee count. |
| `search month sheet` | Drive `fileFolder.getAll` querying for `Bonificaciones_Evidencias_${year}_${month.padStart(2,'0')}`. Receives exactly 1 item via `Limit3`. |
| `exists1` | IF `$json` is not empty (object notEmpty check). True = found. |
| `sheet_id` (true branch) | Set node — extracts `id` into `sheet_id`. |
| `create month sheet` (false branch) | Creates new spreadsheet named `Bonificaciones_Evidencias_<year>_<MM>` (zero-padded month). Expression: `=Bonificaciones_Evidencias_{{ $('merge user-month').first().json.year }}_{{ String($('merge user-month').first().json.month).padStart(2, '0') }}`. |
| `move1` | Moves new spreadsheet to folder `<DRIVE_TRACKING_FOLDER>`. |
| `sheet_id` (after move1) | Both branches converge here. Sets `sheet_id` = Drive file id. |
| `out user-month3` | `combineAll` — joins the full employee list (from `merge user-month`) with the resolved `sheet_id`. Each item now carries `{ id, work_email, month, year, sheet_runner_id, sheet_id }`. Fans into two parallel outputs: `Limit1` and `Loop Over Items`. (A spurious third edge to `out user-month2` input 0 was removed 2026-05-26 — it caused the post-loop path to fire prematurely while the per-user loop was still running.) |

### Region 5: UPDATE STATUS TO 'RUNNING'

| Node | Action |
|---|---|
| `Limit1` | Passes exactly 1 item (first item from `out user-month3` fan-out). |
| `update status` | Google Sheets `appendOrUpdate` on the **runner spreadsheet** (keyed by `month_year = YYYY/MM`). Sets `status = "Running"`, `last_update = $now`, `sheet = sheet_id`, and `webhook = =HYPERLINK("..."; "rerun")` formula. This registers the run as in-progress before any employees are processed. |

### Region 6: LOOP — per-employee processing

| Node | Action |
|---|---|
| `Loop Over Items` | `splitInBatches` (batch size = default, likely 1). Iterates all employee items from `out user-month3`. Output 0 = done (loop finished), Output 1 = next batch (current employee). |
| `out user-month2` | `chooseBranch` input 2 — receives two feeds: the loop's "done" signal (output 0) AND the `out user-month3` fan-out. When the loop finishes, this carries the employee context into the post-loop path. |
| `out user-month` | `chooseBranch` input 2 — receives feed from `out user-month2` and from `update status2` (after OK update). Passes employee context to the data-table query. |
| `get attachments by user-month` | Reads data table `bonificaciones.tmp` (id `FTWrEvTsKKqtdQTR`) filtering by `user_id`, `month`, `year`. Returns all attachment verdicts for this employee/month. |
| `any KO?` | Filter: keeps only rows where `status === false`. |
| `Send a message` | **DISABLED.** Gmail node — would send a Catalan KO notification email to `revisor@basetis.example` (BCC also to `revisor@basetis.example`, replyTo `revisor@basetis.example, responsable2@basetis.example`). The email body references `$json.user.display_name`, `$json.month`, `$json.year`, and `$json.attachment.name`. `executeOnce: true`. |
| `end` | Terminal no-op for the email path. |

The actual `bonificaciones.run` call happens on `Loop Over Items` output 1:

| Node | Action |
|---|---|
| `run` | `executeWorkflow` → `fjdl00exMzxV0olZ` (`bonificaciones.run`). Mode: `each` (one invocation per employee item). `waitForSubWorkflow: true`. Inputs: `{ user_id: Number($json.id), month: Number($json.month), year: Number($json.year) }`. `onError: continueErrorOutput` — error items go to output 1, which feeds BOTH `Loop Over Items` (continue with next employee) and `log error row` (visibility, see below). `alwaysOutputData: true`. |
| `log error row` | **Added 2026-06-10.** Google Sheets `appendOrUpdate` on the month sheet (`documentId = $json.sheet_id`, key `id = ERROR-<employee id>`, idempotent across passes): writes `Correo`, `ko_reason = "ERROR (execució fallida): <message>"`, timestamp. Wired as a **parallel terminal branch** off `run`'s error output — deliberately NOT fed back into the loop, so a Sheets failure can never stall it. Errored employees are visible in the month sheet instead of vanishing into n8n logs. |
| `Search files and folders` | Drive search for `Bonificaciones_Evidencias_<year>_<MM>` (zero-padded month, same canonical name as the month sheet). Expression: `={{ "Bonificaciones_Evidencias_" + $json.year + "_" + String($json.month).padStart(2, '0') }}`. Returns the sheet's Drive file object including its id. |
| `Merge` | `combineByPosition` — pairs `run` output 0 (success result from `bonificaciones.run`, array of verdict rows) with `Search files and folders` output (sheet id). |
| `map columns` | Set node — remaps `bonificaciones.run` result fields to the month spreadsheet's column names: `id ← attachment_id`, `Correo ← work_email`, `Estado evidencia ← status`, `Enlace fichero (Drive) ← url_drive`, `Nombre fichero ← filename`, `Fecha actualizacion ← update_timestamp`, `ko_reason ← ko_reason`. |
| `exists2` | IF `$json.id != null`. True = the mapped row has an id (valid `run` output). False = `run` produced no results (e.g., no attachments). |
| `update` | Google Sheets `appendOrUpdate` on the **month evidence spreadsheet** (id from `$('Merge').item.json.id`), keyed by `id` (= attachment_id). Writes `Correo`, `Estado evidencia`, `Enlace fichero (Drive)`, `Nombre fichero`, `Fecha actualizacion`, `ko_reason`. `alwaysOutputData: true`, `retryOnFail: true`. |
| `Loop Over Items` (again) | Both `update` and `exists2` false-branch return to `Loop Over Items` input 0 to trigger the next batch. |

### Region 7: UPDATE STATUS TO 'OK' + NOTIFY OUTREACH

After the loop finishes, **Loop Over Items output 0 (done) connects DIRECTLY to `Limit2`** (rewired 2026-06-11 — see gotchas: the old `out user-month2` hop silently swallowed the done signal):

| Node | Action |
|---|---|
| `Limit2` | Passes exactly 1 item. |
| `update status2` | Google Sheets `appendOrUpdate` on the **runner spreadsheet** keyed by `month_year`. Sets `status = "OK"` and `last_update = $now`. Expression: `` `${$('merge user-month').first().json.year}/${String($('merge user-month').first().json.month).padStart(2,'0')}` ``. This uses `$('merge user-month')` explicitly rather than `$json.year`/`$json.month` — the latter resolved to `undefined/undefined` because the input at this node (via `Limit2` ← `out user-month2` chooseBranch) carries the `Loop Over Items` done-signal data which has no `month`/`year` fields. Fixed 2026-05-22. |
| `notify (outreach)` | `executeWorkflow` → `mhyJyITzDaXlH5q5` (`bonificaciones.outreach`). Mode: `once`. Inputs: `{ month: Number($('merge user-month').first().json.month), year: Number($('merge user-month').first().json.year) }`. `waitForSubWorkflow: false` (fire-and-forget). `onError: continueRegularOutput`. Added 2026-05-21. The back-edge that previously connected `notify (outreach)` to `out user-month` input 0 was removed 2026-05-22 — `notify (outreach)` now terminates (no downstream successor). |

After `notify (outreach)`, execution terminates. The `out user-month` → `get attachments by user-month` → `any KO?` → `Send a message` → `end` path is now fully disconnected from the post-loop path and is only reachable if reconnected manually.

### Dead path (superseded by outreach)

The `get attachments by user-month` → `any KO?` [**DISABLED**] → `Send a message` [**DISABLED**] path is no longer active. A sticky note on the canvas reads: _"Superseded by 'notify (outreach)' call after update status2. Safe to delete once outreach proves out."_ The `Send a message` Gmail node (hardcoded to `revisor@basetis.example`) had a known bug where the `ko_reason` was not interpolated into the email body.

---

## Output shape

The webhook has `noResponseBody: true` set. The HTTP caller gets an empty 200 as soon as the webhook fires — before any processing begins. There is no structured JSON response.

The observable outputs of a run are:
- **Runner spreadsheet** (`Bonificaciones_Evidencias_runner`): one row per `YYYY/MM`, with `status`, `last_update`, `sheet`, and a `webhook` HYPERLINK formula for easy re-run.
- **Month evidence spreadsheet** (`Bonificaciones_Evidencias_<year>_<MM>`, zero-padded two-digit month): one row per attachment processed, with `Correo`, `Estado evidencia`, `Enlace fichero (Drive)`, `Nombre fichero`, `Fecha actualizacion`, `ko_reason`.
- **n8n data table** `bonificaciones.tmp` (managed by `bonificaciones.run`, not written directly here).
- **Google Drive** files (managed by `bonificaciones.run` → `bonificaciones.upload`).

---

## External services touched

| Service | Node(s) | Operation |
|---|---|---|
| Odoo (`odooApi`, id `ieMSoXbrnEcYpgHm`) | `employee` | `hr.employee.getAll` — reads all bonificaciones-eligible employees |
| Google Drive (`googleDriveOAuth2Api`, id `sNNtRUMJ1e7lA1vA`) | `search sheet`, `move`, `search month sheet`, `move1`, `Search files and folders` | Search + move spreadsheet files in folder `<DRIVE_TRACKING_FOLDER>` |
| Google Sheets (`googleSheetsOAuth2Api`, id `Qw7YEXqXjNutXTEQ`) | `create`, `columns`, `create month sheet`, `update status`, `update`, `update status2` | Create, populate, and upsert into tracking spreadsheets |
| Gmail (`gmailOAuth2`, id `fSiqhTVfG7VmxglY`) | `Send a message` [DISABLED] | KO notification email to `revisor@basetis.example` — dead path, superseded by outreach |
| [`bonificaciones.outreach`](outreach.md) (`mhyJyITzDaXlH5q5`) | `notify (outreach)` | Sub-workflow invocation, fire-and-forget, after month marked OK |
| n8n Data Table | `get attachments by user-month` | Read `bonificaciones.tmp` (id `FTWrEvTsKKqtdQTR`) for post-run KO summary |
| `bonificaciones.run` (`fjdl00exMzxV0olZ`) | `run` | Sub-workflow invocation, one per employee |

---

## Notes & gotchas

- **~~Done-path never fired~~ FIXED 2026-06-11 (direct `Loop` → `Limit2` edge).** `out user-month2` (chooseBranch merge) had its input 0 unconnected since the 2026-05-26 spurious-edge removal. A Merge node with a connected-but-never-fed input sits in `waitingExecution` forever — so the loop's done signal arrived at input 1 and was silently swallowed: `update status2` and `notify (outreach)` **never ran on any completed execution** (first observed on exec 393630, the first run to ever reach the end of the loop after May 26). The done output now feeds `Limit2` directly. `out user-month2`, `out user-month`, `get attachments by user-month`, `any KO?`, `Send a message`, and `end` are all fully orphaned — safe to delete.

- **~~Infinite loop over users~~ FIXED 2026-06-10 (`Limit3`).** The long-standing "loops over the users forever" bug (May's 246-iterations-for-100-users execution 375428, June 10's 118-dispatches-in-76-min execution 390749) was NOT a circular connection: `merge user-month` fed `search month sheet` with the full employee list, the Drive node ran once per item, and `out user-month3` (combineAll) cross-joined 107 identical sheet items × 107 employees = **11,449 loop items** — a ~95-hour "first pass" that re-dispatched every employee ~107 times. `Limit3` (keep-first-1) now collapses the sheet branch to a single item. Side benefit: on a month whose sheet doesn't exist yet, the `exists1` false branch would previously have created 107 duplicate month sheets; now it creates one.

- **Month validation accepts 0.** The `check query` gate uses `>= 0`, so `month=0` passes validation. `bonificaciones.run` validates `1 <= month <= 12` internally, so month 0 would fail there — but `runner` does not pre-reject it. Worth tightening to `> 0`.

- **Two hardcoded Drive folder ids.** The folder `<DRIVE_TRACKING_FOLDER>` appears in: `search sheet`, `move`, `search month sheet`, `move1`, `Search files and folders`. This is a different folder from the bonificaciones evidence root (`<DRIVE_EVIDENCE_ROOT>`) used by `bonificaciones.upload`. The runner's folder holds the tracking spreadsheets; the evidence folder holds the actual annotated files.

- **Runner spreadsheet is a singleton.** `Bonificaciones_Evidencias_runner` is created once and never recreated (the `exists` → true branch skips creation). The `Sticky Note12` inside the workflow flags a known bug: the creation logic for the runner sheets doesn't work as intended and currently creates a separate sheet on each execution. The intended behavior is to update a single page. The `exists` guard was supposed to prevent re-creation, but is the subject of an ongoing bug note.

- **`notify (outreach)` added 2026-05-21; back-edge removed 2026-05-22.** After `update status2` marks the month OK, `notify (outreach)` fires `bonificaciones.outreach` (`mhyJyITzDaXlH5q5`) in fire-and-forget mode (`waitForSubWorkflow: false`). On insertion, a back-edge connected `notify (outreach)` output to `out user-month` input 0. This caused `out user-month` to fire once at end-of-batch (joining with the `out user-month2` signal), sending ~100 items through `get attachments by user-month` and `any KO?` — redundant work given both downstream nodes are disabled. The back-edge was removed; `notify (outreach)` now terminates with no downstream. If outreach fails, runner continues normally (onError: continueRegularOutput).

- **`any KO?` is now disabled.** The `any KO?` filter node is set to `disabled: true` (added 2026-05-21). Together with the already-disabled `Send a message`, the entire `get attachments by user-month` → `any KO?` → `Send a message` → `end` path is effectively dead. A canvas sticky note marks this path as superseded. Safe to delete these nodes once outreach proves out in production.

- **`Send a message` is disabled (was already disabled before 2026-05-21).** The Gmail node has `"disabled": true`. The `to` address is hardcoded to `revisor@basetis.example`; the message body has an empty `<p></p>` where the `ko_reason` detail should appear — a known bug. This path is fully superseded by `notify (outreach)`.

- **`run` has `onError: continueErrorOutput`.** If `bonificaciones.run` fails for any employee, execution continues to `Merge` via output 1 (the error branch). Because `Merge` uses `combineByPosition`, a `run` error output paired with the `Search files and folders` result will produce a row where the `run` fields are the error object, not the expected verdict shape. `map columns` will silently map empty/null values in that case.

- **Sheet name canonical form (fixed 2026-05-21).** All three Drive references — `search month sheet`, `create month sheet`, and `Search files and folders` — now use the canonical format `Bonificaciones_Evidencias_<year>_<MM>` (capital E, zero-padded two-digit month). Previously `create month sheet` used lowercase `e` and an unpadded month, and `Search files and folders` used an unpadded month. This caused Drive lookups to silently fail when the sheet had been created by `search month sheet` under the canonical name.

- **`exists` uses string notEmpty, `exists1` uses object notEmpty, `exists2` uses string notEquals null.** Three different null-check patterns for the same conceptual operation (does the search return a result?). These are not interchangeable in n8n's strict type validation mode.

- **`year-month` year type is string, month is number.** The `run` node casts both with `Number(...)`. `update status` uses template literals (`${$json.year}`) which will stringify the number. Downstream sheet formulas treat both as strings anyway.

- **Limit1 / Limit2 have no explicit limit parameter set.** The `Limit` node defaults to 1 item if no parameter is provided in n8n v1. These are used intentionally to fire `update status` and `update status2` exactly once regardless of how many employees are in the batch.

- **`out user-month3` fans into two destinations:** `Limit1` (for the Running status update) and `Loop Over Items` (to start the per-employee loop). Both fire simultaneously. Its item count now equals the employee count thanks to `Limit3` (input 0 = exactly one `sheet_id` item; input 1 = the employee × month list). The post-loop path (`out user-month2` → `Limit2` → `update status2`) is triggered exclusively by `Loop Over Items` output 0 (the loop-done signal) arriving at `out user-month2` input 1. A spurious third edge from `out user-month3` to `out user-month2` input 0 was removed 2026-05-26: it caused `out user-month2` to receive a premature "done" signal before the loop had run any employees, making the "OK" status write and outreach fire too early.

- **Stale spreadsheet id in `update` node.** The `update` node has a `cachedResultUrl` pointing to a specific spreadsheet (`<DRIVE_SHEET_CACHED>`). This cached reference is used for schema inference only; the actual `documentId` is `$('Merge').item.json.id` (dynamic). Safe in production but can mislead when debugging in the UI.

---

## Sticky-note layout summary

The workflow editor uses these labelled regions (left-to-right on the canvas):

| Sticky Note | Region label | Primary nodes covered |
|---|---|---|
| Sticky Note3 | **GET DATA** | `webhook`, `check query`, `year-month` |
| Sticky Note8 | **SHEETS INFO/PREPARE** | `search sheet`, `exists`, `merge month-sheet1`, `create`, `set columns`, `columns`, `sheet_id1`, `move`, `sheet_runner_id` |
| Sticky Note7 | **GET EMPLOYEE DATA** | `employee`, `merge month-sheet`, `merge user-month` |
| Sticky Note4 | **GET SHEET** | `search month sheet`, `exists1`, `create month sheet`, `move1`, `sheet_id` |
| Sticky Note1 | **Merge info** | `out user-month3` fan-out |
| Sticky Note5 | **UPDATE STATUS TO 'RUNNING'** | `Limit1`, `update status` |
| Sticky Note9 | **LOOP** | `Loop Over Items`, `run`, `Search files and folders`, `Merge`, `map columns`, `exists2`, `update` |
| Sticky Note (0) | **Merge info** | `merge user-month` area |
| Sticky Note2 | **Merge info** | `out user-month2` area |
| Sticky Note6 | **UPDATE STATUS TO 'OK'** | `Limit2`, `update status2` |
| Sticky Note11 | **Merge info** | `out user-month` area |
| Sticky Note10 | **SEND EMAILS** | `get attachments by user-month`, `any KO?` [DISABLED], `Send a message` [DISABLED], `end` — dead path |
| Sticky Note Dead Path | Dead-path deprecation notice | Adjacent to `any KO?` / `Send a message` — "Superseded by 'notify (outreach)'" |
| Sticky Note12 | **BUG FIX** | Documents known sheet-creation bug |
| Sticky Note14/15/16 | Warning icons | Mark the three status-update nodes as potentially broken |
