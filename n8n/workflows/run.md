# `bonificaciones.run(user_id, month, year)`

Top-level orchestrator for the *Bonificaciones a la Seguridad Social* document-validation pipeline. Called once per (employee, month, year) tuple. Pulls the employee's timesheet attachments from Odoo, asks `bonificaciones.analyze` whether each attachment shows valid evidence of work, optionally annotates the file via `bonificaciones.edit` when the verdict passes but some fields were only implied (not literally visible), then archives the result on Google Drive via `bonificaciones.upload`. The verdict is upserted into a tracking data table so subsequent runs skip already-OK attachments.

| Field | Value |
|---|---|
| Workflow id | `fjdl00exMzxV0olZ` |
| Display name | `bonificaciones.run(user,month)` (stale — actual inputs are `user_id`, `month`, `year`) |
| n8n instance | `flows1.basetis.com` |
| Active | yes |
| Node count | 42 (31 functional + 11 sticky notes) |
| Trigger | `executeWorkflowTrigger` — invoked as a sub-workflow |
| Caller policy | `workflowsFromSameOwner` |
| Available in MCP | yes |
| Credentials | `odooApi` |
| Direct callers | [`bonificaciones.runner`](runner.md) (`OMPvQVLSQLh1YDhi`) — the primary scheduled/human entrypoint that sits in front of `run` |
| Calls | [`bonificaciones.analyze`](analyze.md) (`b9UyZmqp9XPfFvPD`), [`bonificaciones.edit`](edit.md) (`667L35Duz8IaeV4M`), [`bonificaciones.upload`](upload.md) (`ii0EGyOZVrJF4Z73`) |

---

## Inputs (workflow trigger schema)

| Field | Type | Notes |
|---|---|---|
| `user_id` | number | Odoo `hr.employee.id` of the worker being validated |
| `month` | number | 1–12 |
| `year` | number | full year (e.g. 2026) |

The trigger node `exec` declares these explicitly in `workflowInputs.values`.

---

## High-level flow

```
exec
  └─► check month (1 ≤ month ≤ 12)
       ├─ false ──► Stop and Error: "Bad input (month)"
       └─ true ──► (fans out to three parallel paths) ─────────────────────────────────────────┐
                  ├─► employee (Odoo hr.employee, filtered by benefits_ss=2 & active & id)      │
                  ├─► month-range (compute from / to dates from year+month)                     │
                  └─► exec-data (save work_email to execution metadata)                         │
                                                                                                ▼
                                                            employee-month (merge combineAll: employee × month-range)
                                                                          │
                           ┌──────────────────────────────────────────────┤
                           ▼                              ▼               ▼
                   timesheets (Odoo)               set-user          exec-data
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
   attachment (Odoo ir.attachment)  timesheet lines (Odoo hr_timesheet.sheet.line)
             │                           │
     set-attachment               remove duplicates (by account_id[0])
             │                           │
             │                    code name (regex → code + name)
             │                           │
             │                    filter CAs (drop B-LEAV-, B-2OPE-, B-1PPL-, B-TEAM-)
             │                           │
             │                    aggregate-accounts
             │                           │
             │                    set-user.accounts
             │                           │
             └─────► merge attachment-accounts (combineAll) ◄─┘
                                   │
                   merge user-attachments-accounts (combineAll, joins with set-user)
                                   │
              ┌────────────────────┴─────────────────────┐
              ▼                                           ▼
       get rows (data table                        filter OK input-1
       bonificaciones.tmp)                         (waits for prev. check OK)
              │
       prev. check OK (filter: status !== true → keep new + KO rows, drop already-OK)
              │
       filter OK (merge combineByPosition: index 0 = prev.check.OK, index 1 = full context)
              │            ← already-OK items dropped; new + KO items pass through
              ▼
      analyze attachment (sub-workflow b9UyZmqp9XPfFvPD)
              │
      needs edit (IF: missing === true AND status === true)
              ├─ true ──► set-text ──► edit file (sub-workflow 667L35Duz8IaeV4M)
              │                                   │ (onError: continueErrorOutput — both
              │                                   │  outputs route to upload file)
              └─ false ──► out-data ──────────────┘
                                                  ▼
                                          upload file (sub-workflow ii0EGyOZVrJF4Z73)
                                                  │
                                          update (data table upsert, keyed by attachment_id)
                                                  │
                                          set out → end
```

---

## Step-by-step logic

### 1. Input validation (`check month`)

IF node. Conditions (AND):
- `$json.month >= 1`
- `$json.month <= 12`

True branch → continues. False branch → `Stop and Error` with message **"Bad input (month)"**. No further work happens.

### 2. Fan-out from `check month` (true branch)

Three nodes receive the same item simultaneously:
- `employee` — Odoo query (step 3)
- `month-range` — date computation (step 4)
- `exec-data` — execution metadata save (saves `work_email` to `n8n.executionData` for searchability in the n8n UI)

Note: `exec-data` is a terminal node — it has no outgoing connections. It is purely a side-effect for n8n execution visibility.

### 3. Fetch employee from Odoo (`employee`)

`hr.employee.getAll` with filters:
- `=benefits_ss.id in [2, 41, 42, 43, 44]` (expanded 2026-06-10 from `= 2`; operator `in`, value expression `={{ [2, 41, 42, 43, 44] }}`. Covers "Bonificació I+D" (2) plus the four duplicate "Bonificació I+D+i" tags (41/42/44 + the "I+D+I" typo variant 43) in `basetis.options.list.values`. Note the leading `=` in `fieldName` — this is how the Odoo n8n node encodes a relational field filter)
- `active = true`
- `id = {{ $json.user_id }}`

Returns fields: `id`, `work_email`, `display_name`. If the employee does not pass all three filters (e.g. `benefits_ss.id != 2`), zero items continue and the workflow silently no-ops.

### 4. Compute month date range (`month-range`)

Code node, `runOnceForEachItem`, Luxon-based:
```js
let from = DateTime.local($input.item.json.year, $input.item.json.month, 1);
let to   = from.endOf("month");
$input.item.json.from = from.toISODate();
$input.item.json.to   = to.toISODate();
return $input.item;
```

Adds `from` and `to` ISO date strings to the item. These bound the timesheet query.

### 5. Merge employee + range (`employee-month`)

Merge node, mode `combine` / `combineAll`. Joins the single employee item (output of step 3) with the single date-range item (output of step 4) into one item carrying all fields: `{ id, work_email, display_name, from, to, year, month, user_id }`.

From here the flow fans out again to `timesheets`, `set-user`, and `exec-data`.

### 6a. Fetch timesheets (`timesheets`)

`hr_timesheet.sheet.getAll` filtered by:
- `employee_id = {{ $json.id }}`
- `date_start >= {{ $json.from }}`
- `date_start < {{ $json.to }}`

Returns only `id`. One item per timesheet sheet. The node has `alwaysOutputData: true`, so when the employee has **no** timesheet for the month it emits a single empty `{}` item.

### 6a-bis. Gate: `has timesheet?` (added 2026-06-10)

Filter — keeps items where `$json.id` is notEmpty (loose). Sits between `timesheets` and its two consumers (`attachment`, `timesheet lines`). It exists to kill the empty `{}` item from `alwaysOutputData`: before this gate, that item flowed into the downstream Odoo queries with `id = undefined`, which made them return **unbounded result sets** and crash the sub-execution with `Maximum call stack size exceeded` (observed 2026-06-10 for three new-cohort recent hires with no April timesheet). With the gate, an employee without a timesheet is a clean no-op. From each surviving sheet item the flow forks to `attachment` and `timesheet lines`.

### 6b. Fetch timesheet attachments (`attachment`)

`ir.attachment.getAll` where:
- `res_id = {{ $json.id }}` (the timesheet sheet id)
- `res_model = "hr_timesheet.sheet"`

Returns fields: `id`, `local_url`, `mimetype`, `name`, `datas` (base64), `type`, `create_date`, `res_name`.

Then `set-attachment` wraps the entire attachment object into `{ attachment: <ir.attachment row> }` for downstream consumption.

### 6c. Fetch timesheet lines → CA accounts pipeline (parallel to 6b)

`hr_timesheet.sheet.line.getAll` filtered by `sheet_id = {{ $json.id }}`. Returns only `account_id` (Odoo many2one: `[numeric_id, "label"]`).

| Node | Action |
|---|---|
| `remove duplicates` | Deduplication by `account_id[0]` — drops lines with the same account numeric id. |
| `code name` (Set) | Regex `^\[(B[\w-]+)\]\W+(.*)` on `account_id[1].trim()`. Capture group 1 → `code` (e.g. `B-FIN-034-001`); group 2 → `name` (human-readable project label). |
| `filter CAs` | Keeps only lines where `code` does NOT start with: `B-LEAV-`, `B-2OPE-`, `B-1PPL-`, `B-TEAM-`. All four exclusions combined with `AND` (all four must be absent). |
| `aggregate-accounts` | Aggregate all item data into `{ accounts: [...] }`. Each entry is `{ code, name, account_id, ... }`. |
| `set-user.accounts` | Set node: `user.accounts = $json.accounts`. Restructures as nested user object for the subsequent merge. |

### 7. Merge attachments × accounts × user context

Two successive merge (combineAll) nodes:

1. **`merge attachment-accounts`**: combines `set-attachment` output (index 0) with `set-user.accounts` output (index 1). Output per item: `{ attachment: {...}, user: { accounts: [...] } }`.

2. **`merge user-attachments-accounts`**: combines the above (index 0) with `set-user` output (index 1). `set-user` emits `{ user: <employee-month row> }`. Output per item: `{ attachment: {...}, user: { id, work_email, display_name, from, to, year, month, user_id, accounts: [...] } }`.

After this point each item carries the full context needed for analysis.

`merge user-attachments-accounts` fans its output to **two** downstream nodes simultaneously:
- `get rows` (index 0) — data-table cache check
- `filter OK` (index 1) — the full context held in reserve while the cache check runs

### 8. Dedupe against previous successful runs

- **`get rows`** queries data table `KNIh7zA43LnUQvgw` ("bonificaciones.tmp") for rows where `attachment_id = $json.attachment.id`. Limit 1.

- **`prev. check OK`** (Filter node) implements the **resume-mode cache gate** (fixed 2026-05-21). It passes through items where `$json.status` is NOT equal to `true` (operator: `boolean.notEquals`, rightValue: `true`, typeValidation: `loose`). This means:
  - `status = false` → passes (KO retry)
  - `status = null / undefined / missing` → passes (new attachment, no row yet in data table)
  - `status = true` → dropped (already OK, skip reprocessing)

- **`filter OK`** (Merge, `combineByPosition`) pairs:
  - Index 0: output of `prev. check OK` (items that need processing: new + KO)
  - Index 1: full context items from `merge user-attachments-accounts`

  The combineByPosition merge only emits an output item when *both* inputs have a corresponding item at the same position. Already-OK attachments are dropped by `prev. check OK` and therefore produce no pair at index 0, so they are silently skipped. New and KO attachments pass `prev. check OK` and are paired with their full context, proceeding to `analyze attachment`.

  **Resume-mode semantics:** run the same (employee, month, year) tuple multiple times safely. Already-OK attachments are skipped. KO attachments are retried. New attachments are processed. The pipeline is fully idempotent for the OK case.

### 9. Analyze attachment (`analyze attachment`)

Calls [`bonificaciones.analyze`](analyze.md) (`b9UyZmqp9XPfFvPD`) with:
```json
{ "user": <full user object incl. accounts>, "attachment": <attachment object incl. base64 datas> }
```
Mode: `each` (one sub-execution per item), `waitForSubWorkflow: true`.

Returns: `{ email, name, date, project_name, project_ca, ko_reason, status, missing, ...evidence }`. See [analyze.md](analyze.md) for field semantics.

### 10. Decide if the file needs annotation (`needs edit`)

IF node. Conditions (AND):
- `$json.missing` is truthy (`boolean.true`)
- `$json.status` is truthy (`boolean.true`)

**This means: edit only when the analysis PASSED (`status = true`) but at least one field was inferred rather than visibly present (`missing = true`).** A file that failed (`status = false`) does NOT trigger edit and goes straight to `out-data`.

- **True branch (approved, fields implied):** `set-text` → `edit file`
  - `set-text` builds overlay text:
    ```
    {{ $('filter OK').item.json.user.display_name }} ({{ $json.date.value_found }}) {{ $json.project_ca.value }}: {{ $('set-user.accounts').item.json.user.accounts.find((item) => item.code == $json.project_ca.value).name }}
    ```
    The account name is looked up from `set-user.accounts`'s item (not from the current item's `user.accounts`) using `find` by `code === project_ca.value`.
  - `edit file` is called with `onError: continueErrorOutput`. Both the success output (index 0) and the error output (index 1) connect to `upload file`. An edit failure still proceeds to upload.
  - `edit file` workflowInputs: `text = $json.text`, `data = $('filter OK').item.json.attachment.datas`, `mimetype = $('filter OK').item.json.attachment.mimetype`, `filename` = computed (see below).

- **False branch (rejected, or rejected without missing fields):** `out-data` sets `data = $('filter OK').item.json.attachment.datas` (original base64) and passes the full context through to `upload file`.

### 11. Filename construction

The filename passed to both `edit file` and `upload file` is computed inline:

```js
// When status === true (OK):
`${date.value}--${name.value}--${project_ca.value}--OK--${attachment.id}`

// When status === false (KO):
`${user.year}-${user.month}--${user.display_name}--KO--${attachment.id}`
```

Note: the `upload file` node's filename expression uses `$('filter OK').item.json.attachment_id` (the top-level `attachment_id` field) for the OK path, while `edit file` uses `$('filter OK').item.json.attachment.id` (nested). Ensure these fields are equivalent in the data flowing through `filter OK`.

### 12. Upload to Drive (`upload file`)

Calls [`bonificaciones.upload`](upload.md) (`ii0EGyOZVrJF4Z73`) with:
```js
{
  filename: (status ? <OK name> : <KO name>),
  data: (missing && status && $json.data) ? $json.data  // edited binary from edit file
       : $('filter OK').item.json.attachment.datas,     // original binary (also the edit-failure fallback)
  path: `${user.year}/${user.month}/${user.display_name}`
}
```

The `&& $json.data` guard was added 2026-06-10: items arriving via `edit file`'s **error output** carry no `data` field, and before the guard the expression passed `null` into `bonificaciones.upload`, whose `base64 decode` node threw `Received null` and killed the whole sub-execution (this is what took down 13 of 19 employees in the 2026-06-10 morning run, triggered by the retired `gemini-3-pro-preview` model inside `edit`). With the guard, a failed edit degrades to uploading the original attachment.

Mode: `each`, `waitForSubWorkflow: true`.

Returns Drive metadata. `bonificaciones.run` reads `webViewLink` and `originalFilename` from the result.

### 13. Persist verdict (`update`)

Upsert into data table `KNIh7zA43LnUQvgw` keyed by `attachment_id`. Columns written:

| Column | Expression source |
|---|---|
| `status` | `$('analyze attachment').item.json.status` |
| `attachment_id` | `$('filter OK').item.json.attachment.id` |
| `user_id` | `$('filter OK').item.json.user.id` (note: trailing whitespace in the expression — `"  "` after the expression) |
| `notification_date` | `$now` |
| `year` | `$('filter OK').item.json.user.year` |
| `month` | `$('filter OK').item.json.user.month` |
| `ko_reason` | `$('analyze attachment').item.json.ko_reason` |
| `work_email` | `$('filter OK').item.json.user.work_email` |
| `filename` | `$json.originalFilename` (from `upload file` output) |
| `drive_url` | `$json.webViewLink` (from `upload file` output) |

Upsert filter: `attachment_id = $('filter OK').item.json.attachment.id`.

### 14. Output (`set out` → `end`)

Final emitted item:
```json
{
  "user_id":           "<string>",
  "attachment_id":     "<string>",
  "status":            true | false,
  "year":              2026,
  "month":             "05",
  "work_email":        "usuari@basetis.example",
  "filename":          "<Drive filename>",
  "url_drive":         "https://drive.google.com/...",
  "update_timestamp":  "2026-05-21T11:22:33+02:00",
  "ko_reason":         "no ko | No s'ha trobat: ..."
}
```

`update_timestamp` is set to `$now.setZone("Europe/Madrid").toISO()`.

---

## Output shape

The workflow emits one item per processed attachment. Shape as above (step 14). If zero attachments exist for the employee × month, the workflow produces no output items (silent no-op). If the employee does not pass the `benefits_ss.id = 2` filter, same outcome.

---

## External services

| Service | Operation | Credential / ID |
|---|---|---|
| Odoo | Read `hr.employee` | `odooApi` |
| Odoo | Read `hr_timesheet.sheet` | `odooApi` |
| Odoo | Read `hr_timesheet.sheet.line` | `odooApi` |
| Odoo | Read `ir.attachment` (incl. `datas`) | `odooApi` |
| n8n Data Table | Read + upsert `bonificaciones.tmp` | Table id `KNIh7zA43LnUQvgw`, project `pMfqqRQs2QVtKEiA` |
| `bonificaciones.analyze` | OCR + AI validation of attachment | Sub-workflow `b9UyZmqp9XPfFvPD` |
| `bonificaciones.edit` | Text overlay on file | Sub-workflow `667L35Duz8IaeV4M` |
| `bonificaciones.upload` | Idempotent Google Drive write | Sub-workflow `ii0EGyOZVrJF4Z73` |

This workflow does **not** call `bonificaciones.attachments` (`5e7hycwNYIIxSzKO`) — that workflow is not wired here.

---

## Notes & gotchas

### Resume-mode cache gate (fixed 2026-05-21)

The `filter OK` merge (step 8) implements resume-mode: `prev. check OK` passes items where `status !== true` (operator: `boolean.notEquals`, rightValue: `true`, typeValidation: `loose`). This means:
- `status = true` (already OK) → dropped by `prev. check OK` → no pair in `filter OK` → skipped entirely
- `status = false` (KO) → passes → retried
- no row yet (new attachment, `get rows` returns nothing, `$json.status` is undefined) → passes (loose typeValidation treats undefined as not-equal-to-true) → processed fresh

This is the correct idempotent/resume behaviour. A previous bug had the condition inverted (`boolean.true` operator), causing already-OK attachments to be reprocessed and new attachments to be silently dropped.

### `needs edit` condition is `missing AND status` (not `missing AND NOT status`)

The old documentation stated that the edit branch runs when the file was *rejected*. The actual JSON condition is `missing === true AND status === true` — meaning edit triggers when the file is **approved but contains implied (not visibly legible) fields**. A rejected file (`status = false`) always takes the `out-data` path and is uploaded as-is with a KO filename.

### CA exclusions

Four CA code prefixes are dropped from the accounts list before any analysis:
- `B-LEAV-` (leave / absence)
- `B-2OPE-` (second-operation work)
- `B-1PPL-` (personal time)
- `B-TEAM-` (team-internal admin)

These CAs are not eligible for *bonificaciones SS*. If an employee has timesheets only on excluded CAs, `aggregate-accounts` outputs zero accounts, and `analyze` receives an empty `user.accounts` array.

### Employee eligibility filter

`hr.employee.getAll` uses three filters (AND):
- `=benefits_ss.id in [2, 41, 42, 43, 44]` — employees enrolled in any of the bonificaciones benefit tags (expanded 2026-06-10; previously only id 2)
- `active = true` — no archived employees
- `id = {{ user_id }}` — scoped to the requested user

If `user_id` does not match all three, the workflow returns nothing. **Keep this filter in sync with `runner`'s `employee` node** — if `runner` dispatches an employee that this filter rejects, the sub-execution silently no-ops.

### `edit file` `onError: continueErrorOutput`

Both the success output (output 0) and the error output (output 1) of `edit file` are wired to `upload file`. An edit failure silently falls through to upload the **original** file — this fall-through only actually works since 2026-06-10, when the `&& $json.data` guard was added to `upload file`'s data expression (see step 12); before that, the error item's missing `data` field crashed `upload` with `Received null`. The error is still not recorded anywhere in the data table — the attachment is stored as if the analysis verdict applied to the un-annotated original.

### Trailing whitespace in `user_id` expression

The `update` node's `user_id` column expression ends with `"  "` (two trailing spaces after the closing `}}`). This is cosmetic in most cases but may produce unexpected string values if the expression is ever used as a numeric id.

### `exec-data` is a terminal side-effect node

`exec-data` (the execution metadata node) sits off `employee-month` and records `work_email`. It has no outgoing connections. It does not affect data flow — it only makes runs searchable in the n8n UI by email address.

### `bonificaciones.runner` is the upstream caller

`run` is NOT typically invoked directly. `bonificaciones.runner` (`OMPvQVLSQLh1YDhi`) sits in front of it and is responsible for iterating employees and calling `run` per (employee, month, year). A human or cron targeting the pipeline should invoke `runner`, not `run`, unless testing a single employee directly.

### Display name mismatch

The workflow's display name in n8n is `bonificaciones.run(user,month)` — it is missing the `year` parameter. The `exec` trigger schema correctly declares all three inputs (`user_id`, `month`, `year`). The display name is stale.

---

## Sticky-note layout

The workflow canvas is divided into 11 sticky-note regions (left → right):

| # | Label | Nodes covered |
|---|---|---|
| 1 | **Get month data** | `exec`, `check month`, `Stop and Error`, `employee`, `month-range`, `employee-month`, `exec-data` |
| 2 | **Merge info** (small, near employee-month) | `employee-month` area |
| 3 | **Get Project** (large band) | `timesheets`, `attachment`, `timesheet lines`, `set-attachment`, `remove duplicates`, `code name`, `filter CAs`, `aggregate-accounts`, `set-user.accounts` |
| 4 | **Timesheet** (sub-band within Get Project) | `timesheets`, `attachment`, `timesheet lines` |
| 5 | **Merge info** (near merge attachment-accounts) | `merge attachment-accounts` |
| 6 | **Merge info** (near merge user-attachments-accounts) | `merge user-attachments-accounts` |
| 7 | **Get user data** | `set-user`, `merge user-attachments-accounts`, `get rows` |
| 8 | **Document analysis** | `prev. check OK`, `filter OK`, `analyze attachment` |
| 9 | **Check if edit** | `needs edit`, `set-text`, `out-data` |
| 10 | **Edit if info is missing from attachment** | `edit file` |
| 11 | **Upload** | `upload file`, `update`, `set out`, `end` |
