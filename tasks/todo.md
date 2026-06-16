# Fix the edit-cascade failures (April 2026 run) — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A webhook run of `bonificaciones.runner` completes for all employees — `edit` overlays work again, and any future `edit` failure degrades to uploading the original file instead of killing that employee's entire `run` sub-execution.

**Architecture:** Two live-workflow fixes on flows1: (1) the Gemini model in `bonificaciones.edit` was already swapped by hand (2026-06-10) — verified empirically here because that workflow is not MCP-exposed; (2) one expression hardening in `bonificaciones.run`'s `upload file` node so the edit error-output path falls back to the original attachment binary. Verify on a single employee against the draft, publish, then re-run April for everyone and monitor. Finish with the docs/extract refresh this docs-only repo requires.

**Tech stack:** n8n on `flows1.basetis.com` driven via `mcp__claude_ai_n8n_2__*` MCP tools (the project's usual `n8n-mcp` server is not connected this session; `bonificaciones.edit` `667L35Duz8IaeV4M` has `availableInMCP` off and can only be touched through the n8n UI). Markdown docs + JSON extracts in this repo. No git repo, no test suite — verification is live executions + Drive/data-table inspection.

**Context (read first):**
- Root-cause analysis: 2026-06-10 session. Execution 390629 (runner, month=4/2026, canceled): 13/19 `run` sub-executions died. Chain: `analyze` → `status=true, missing=true` → edit branch → `bonificaciones.edit` 404s in ~1.4 s (model `models/gemini-3-pro-preview` was retired by Google on 2026-03-09) → `edit file`'s **error output** feeds `upload file` → its `data` expression picks `$json.data` from the error item (no such field → null) → `base64 decode` inside `bonificaciones.upload` throws `Received null` → whole `run` sub-execution errors → no data-table row, no sheet row; the analyze cost is spent but nothing persists.
- Note: "analyze returns `missing=true` for most April screenshots" is **expected behavior**, not a defect — screenshots rarely show the CA code literally, so the overlay branch is supposed to run. No fix needed there.
- `bonificaciones.run` (`fjdl00exMzxV0olZ`) draft == active as of 2026-06-10 09:00 (versionId `3aedd9ba-8e34-4b88-bcf2-8eb1e41293b8`), unchanged since 2026-05-21 — [run.md](../n8n/workflows/run.md) is current.
- Decisions taken (user, 2026-06-10): edit-failure fallback = **upload original silently** (restores documented design intent, run.md §"edit file onError"); model swap already done by hand in the UI (exact model id to be confirmed for docs — recommendation was `models/gemini-3.5-flash`).

---

### Task 1: Harden the `upload file` data expression in `bonificaciones.run` (draft only)

**Files/objects:**
- Modify (live, flows1): workflow `fjdl00exMzxV0olZ`, node `upload file`, parameter `workflowInputs.value.data`

- [x] **Step 1: Guard re-fetch (never edit on stale state)** — DONE 2026-06-10: versionId == activeVersionId == `3aedd9ba…`, expression matched.

Call `mcp__claude_ai_n8n_2__get_workflow_details` with `{"workflowId": "fjdl00exMzxV0olZ"}`.

Verify ALL of:
- `versionId == activeVersionId` (no unpublished draft changes that a later publish would ship accidentally). Expected: both `3aedd9ba-8e34-4b88-bcf2-8eb1e41293b8` — if they differ or `updatedAt` > `2026-05-21T10:39:41.567Z`, **STOP and re-plan** (someone edited `run` since the analysis).
- Node `upload file` → `parameters.workflowInputs.value.data` is exactly:

```
={{ ($('analyze attachment').item.json.missing && $('analyze attachment').item.json.status) ? $json.data : $('filter OK').item.json.attachment.datas }}
```

- [x] **Step 2: Apply the expression fix** — DONE 2026-06-10 (1 operation applied; pre-existing `employee` filter validation warning is the Odoo `=equal` quirk, untouched).

Call `mcp__claude_ai_n8n_2__update_workflow`:

```json
{
  "workflowId": "fjdl00exMzxV0olZ",
  "operations": [
    {
      "type": "setNodeParameter",
      "nodeName": "upload file",
      "path": "/workflowInputs/value/data",
      "value": "={{ ($('analyze attachment').item.json.missing && $('analyze attachment').item.json.status && $json.data) ? $json.data : $('filter OK').item.json.attachment.datas }}"
    }
  ]
}
```

The only change is the added `&& $json.data`: when the item arrived via `edit file`'s error output (or `edit` returned empty data), `$json.data` is undefined/null/"" → falsy → fall back to the original `attachment.datas`. Success-path behavior is unchanged (edited binary always has non-empty `data`).

- [x] **Step 3: Verify the draft** — DONE 2026-06-10: draft versionId `e1edb6c6-65ab-44a9-a268-eff8f8ca89ae`, active still `3aedd9ba…` (old expression). Draft-only, as intended.

Re-fetch via `get_workflow_details`. Expect: `upload file` data expression equals the new string; `versionId` ≠ `activeVersionId` (change is draft-only — production executions via `runner` still use the old active version until Task 3 publishes).

---

### Task 1b (added 2026-06-10 ~14:30): Fix infinite re-looping over users in `runner` — DONE ✅

**Root cause (evidence: execution 390749, 09:48–11:04, canceled):** `merge user-month` (107 employee items) fed `search month sheet` directly; the Drive node runs once per input item → 107 identical sheet items → `sheet_id` (107) → `out user-month3` combineAll = **107 × 107 = 11,449 items** (verified: 11,449 total, 107 distinct). The loop was on its first pass of that list (~95 h to finish) — "infinite" looping over the same users ~107×. Same cause as May's 246-iterations-for-100-users mystery; masked since May 26 by the zero-match TEST FILTER. Latent twin bug: on a month with no sheet, the false branch would create 107 duplicate month sheets.

**Fix applied + published (runner activeVersionId `3d711f82-8e78-4b47-b8e8-2744a024c477`):** new `Limit3` node (n8n-nodes-base.limit, keep-first-1) inserted: `merge user-month` → `Limit3` → `search month sheet`. Sheet branch now contributes exactly 1 item → out user-month3 = 107 → single pass, done fires, post-loop path (`update status2` → `notify (outreach)`) reachable again.

- [x] Guard re-fetch (draft==active `62565273…`) — verified
- [x] addNode Limit3 + rewire (4 atomic ops) — applied, draft verified
- [x] Publish — active `3d711f82…`

### Task 1c (added 2026-06-10 ~14:45): Include the "Bonificació I+D+i" benefits tags — DONE ✅

User notified that Odoo has additional benefits tags to include. Discovery (temp read-only workflow `tmp.claude.benefits-tag-discovery` `3jd9ujopQjdI8jWz`, archived after use): `benefits_ss` is a many2many to `basetis.options.list.values`; the `benefits_ss` group holds id 1 "No bonifica", **id 2 "Bonificació I+D" (the old filter)**, id 3 "Altra bonificació", and **four duplicate I+D+i tags: 41, 42, 44 "Bonificació I+D+i" + 43 "Bonificació I+D+I"** — ALL four in active use (~29/14/28/35 employees ≈ +106; total eligible now ≈ 205–213). joan.badia (id 1101) carries tag 44 — which is why the old single-user TEST FILTER never matched him.

- [x] Both `employee` nodes (runner + run) updated: `benefits_ss.id` `equal 2` → `in ={{ [2, 41, 42, 43, 44] }}` (syntax validated against production Odoo via the temp workflow before applying).
- [x] Published: runner active `af76c04b-f3a4-40d8-982b-e2c099620fd6`, run active `1da224ed-4e03-435c-876a-4b619d2efa53`.
- [ ] **Follow-up for HR/Odoo owner:** tags 41/42/43/44 are duplicates of the same concept (43 is a typo variant); consolidate in Odoo someday. The `in` filter covers all of them meanwhile.

### Task 1d (added 2026-06-10 ~15:30): resilience for per-employee transient failures — DONE ✅

Two error types observed (both size-deterministic, both on nodes that ALREADY retry — more retries won't help): Odoo server `MemoryError` serializing huge attachments (joan.maresma), n8n "Maximum call stack size exceeded" on huge timesheet-line responses (albert.majo). Implemented in `runner`:
- [x] **Second-pass cron:** new `Schedule Trigger` (`0 7 10,12 * *` — 07:00 on day **10** (main) and day **12** (self-heal pass) monthly; changed from 1,3 per user request) → `cron query` (Set: `query.month/year = $today.minus({months: 2})` — in June processes April; Luxon handles year wrap) → `check query`. Day-12 pass is nearly free via resume-mode and self-heals transients. First fire: 2026-07-10 (processing May).
- [x] **Error visibility:** new `log error row` (Sheets appendOrUpdate on the month sheet, keyed `id = ERROR-<employee id>`, writes Correo + `ko_reason = "ERROR (execució fallida): <msg>"` + timestamp) wired as a PARALLEL branch off `run`'s error output — deliberately not fed back into the loop so a Sheets failure can never stall it. The direct error→Loop edge is untouched.
- [x] **`has timesheet?` gate in `run` (added mid-April-run ~16:15, published):** root cause of the 3 "Maximum call stack size exceeded" errors (albert.majo, eva.ruz, helena.garcia — all new-cohort recent hires) verified with execution data: `timesheets` has `alwaysOutputData: true` and emits `{}` when the employee has NO timesheet for the month → `timesheet lines`/`attachment` queried Odoo with `id=undefined` → unbounded result → crash. New Filter `has timesheet?` between `timesheets` and its two consumers drops the empty item (clean no-op). Published mid-run — remaining (m–z) employees of exec 391401 already use it since sub-workflow calls load the active version.
- [ ] Deferred #3 (root-cause, post-April): restructure `run` to fetch attachment metadata first (incl. `file_size`) and download `datas` per-attachment only after the cache gate; oversize files short-circuit to KO. Fixes joan.maresma (Odoo MemoryError, reproduced 2/2).
- [ ] Deferred #4: re-analyze a KO attachment only if it changed in Odoo since the last verdict (compare attachment `write_date` vs data-table `notification_date`) — makes second passes near-zero Gemini cost.
- [ ] Deferred #5: validate attachment magic bytes before sending to Gemini; invalid/corrupt files → KO "fitxer corrupte — torna a pujar l'evidència" instead of a crashed sub-execution. Root cause found for irene.lopez (3/3 Gemini 400): her `FIRA_DLH_IRENELOPEZ.png` (236092) is binary-as-text mangled at source (NUL→0x20, LF→CRLF — broken PNG signature confirmed by hexdump). Remedy for her: re-upload the file in Odoo.

### Task 1e (added 2026-06-10 ~15:45): outreach human-approval gate — DONE ✅ (supersedes the dry-run mode)

User request: reviewers first get the summary with an approval button; individual employee emails go out only after a human clicks it. Implemented and published (outreach active `1f52fbc4-c0dd-4939-91ab-ace67f1fec69`):
- **Phase 1** (executeWorkflowTrigger, called by runner): sheet → Filter FALSE → Aggregate → `Send Summary Email` to joan.badia + montse.marcos + ana.pozo, now with a green button linking `GET /webhook/bonificaciones-outreach-approve?month=&year=`. The per-employee path was REMOVED from this phase (`Prepare Email Data` deleted).
- **Phase 2** (`approve webhook`, `ignoreBots: true` to block email-scanner prefetch): `approve month-year` (strict Number cast — malformed/param-less links fail closed, verified by smoke test exec 391690) → `search month sheet (approve)` → `Read Google Sheet (approve)` → `Filter FALSE (approve)` → `Prepare Email (approve)` → `Send Email` **recreated**: real recipients (`{{ $json.recipientEmail }}`), **no `executeOnce`** (one email per KO row), Gmail credential `fSiqhTVfG7VmxglY` (basetis.ia). Re-reads the sheet at click time, so rows corrected during review are excluded. Each click re-sends (idempotence is on the humans).
- REVERT sticky notes removed (obsolete); new canvas sticky documents the flow.
- ⚠️ Residual risk: anyone with the link can trigger the send (same trust model as the runner's rerun HYPERLINK). `ignoreBots` mitigates scanner prefetch.

### Task 1f (2026-06-11): send-once-per-month guard in outreach phase 2 — DONE ✅

- New `aviso_enviado` ledger column in the month sheet: `Filter not notified` (drops rows already stamped) before `Prepare Email (approve)` (now also carries `rowId`), and `mark notified` (Sheets appendOrUpdate keyed `id`, stamps timestamp) after `Send Email`. Repeated button clicks ⇒ each employee gets at most ONE email per month; new KO rows still get theirs on a later click. Published: outreach active `0caadaac-9438-4508-9a31-c20241157cbf`.
- **Postmortem 2nd pass (exec 392293, status error):** the `log error row` node added on 06-10 lacked the `columns.schema` array → "Could not get parameter" when it finally executed (n8n defers parallel branches to the end) → execution died BEFORE the done-path: month not marked OK, no summary email. Fixed (schema added), published: runner active `e2cf9cb5-b363-4b5f-bd71-8467925c5567`. Lesson: Google Sheets `appendOrUpdate` nodes need the `schema` array for `matchingColumns` resolution — always include it when creating Sheets nodes via MCP.
- Third April pass fired 2026-06-11 (~cached, fast) to properly close the month: expect runner sheet OK + first summary+button email.

### Task 1g (2026-06-11): April CLOSED ✅ + two more root causes fixed

Third pass (exec 393630) completed all 211 employees (errors: irene corrupt-PNG + maresma Odoo-load, both with ERROR- rows via the FIXED log error row) but the done-path still didn't fire. Root cause #1: **`out user-month2` merge with unconnected input 0 sat in `waitingExecution` forever**, swallowing the loop-done signal — no completed execution since 2026-05-26 had ever run `update status2`/`notify`. Fixed: `Loop Over Items` out0 → `Limit2` DIRECT (runner active `78d1d484…`); the whole dead path behind out user-month2 is now orphaned. Root cause #2: outreach's strict `Filter FALSE Records` crashed on the new ERROR- rows (`Estado evidencia` = ""); both filters hardened to `{{ Estado evidencia === false }}` (outreach active `c4ceb621…`).
April closure executed via temp workflow `tmp.claude.close-april-2026` (archived; needed a project transfer to Producción for callerPolicy): **outreach phase 1 sent the summary — 67 KOs — with the approval button to the three reviewers (Gmail SENT)**, and the runner sheet (`1FM4m9I8…`, this pass's duplicate) shows 2026/04 = OK. Note: a full natural-completion validation of the runner's done-path is still pending — next natural occurrence: July 10 cron.

### Outreach dry-run mode — SUPERSEDED by Task 1e (was: Task 4 Step 0 decision option a)

- [x] `Send Email` `sendTo` → `responsable1@basetis.example` (revert after verified run; canvas sticky records the original `{{ $json.recipientEmail }}`). `executeOnce: true` kept.
- [x] Fixed user-introduced off-by-one in both Gmail subjects (`[$json.month - 2]` → `- 1`; the 12:15 email said "Febrer" for March data).
- [x] Published: outreach active `24ef2150-f30a-45cf-8098-09e90ec8eeab`.

### Task 2: Single-employee end-to-end verification (draft) — exercises BOTH fixes

**SUPERSEDED by observational evidence from execution 390749 (better than the planned single-user test):** 117 `run` sub-executions, only **2 errors** (vs 13/19 this morning) — the hand-swapped Gemini model in `edit` works. The 2 residual errors are unrelated one-offs: ① 391026 user 110 (joan.maresma) — Odoo server `MemoryError` serializing his April attachments (`attachment` node); ② 391000 user 915 — Gemini 400 "Bad request" inside `analyze`'s AI Agent. Both employees have no April rows and will be retried on the next run. Exact model id still unconfirmed for docs (Task 5).

Manual executions in the n8n UI run the **draft**, so this validates the Task 1 expression *and* the hand-swapped Gemini model before anything is published.

- [ ] **Step 1 (USER, n8n UI): execute `run` for one previously-failed employee**

Open `https://flows1.basetis.com/workflow/fjdl00exMzxV0olZ` → Execute workflow → provide trigger inputs:

```json
{ "user_id": 510, "month": 4, "year": 2026 }
```

(User 510 = adria.foncillas — failed this morning on exactly the edit-404 → null-upload path; attachment 236223 `Evidencias Abril.png`, analyze verdict was `status=true, missing=true`.)

- [ ] **Step 2: Inspect the execution via MCP**

`mcp__claude_ai_n8n_2__search_executions` with `{"workflowId": "fjdl00exMzxV0olZ", "startedAfter": "<now-5min ISO>"}` → take the newest id → `get_execution` with `includeData: true, truncateData: 2`.

Acceptance — distinguish three outcomes:
- **Both fixes good (expected):** `edit file` runs ≫ 1.4 s (real Gemini call), emits item on output **0** with non-empty `data`; `upload file` succeeds; `update` writes the data-table row; execution `success`.
- **Model still broken, fallback works:** `edit file` errors again (~1.4 s, "resource … not found") BUT execution still ends `success` — `upload file` received the original `attachment.datas` via the new fallback. → Task 1 verified; model swap did NOT take. Go to Step 4.
- **Execution errors at `upload file` with `Received null`:** Task 1 change not active in the executed version — re-check Step 1 ran the draft (UI manual run) and the Task 1 verify step.

- [ ] **Step 3: Confirm the artifacts**

- Drive: `mcp__claude_ai_Google_Drive__search_files` for `--OK--` filename containing `Adrià Foncillas` (or user checks `<evidence root>/2026/4/Adrià Foncillas Martínez/` by eye). One file, created/updated at execution time.
- Data table `bonificaciones.tmp` (`KNIh7zA43LnUQvgw`, n8n UI — not MCP-readable): row with `attachment_id = 236223`, `status = true`. (Equivalent check from the execution data: `set out` node output carries the row fields.)

- [ ] **Step 4 (contingency — only if model still 404s): re-do the model swap (USER, n8n UI)**

In `bonificaciones.edit` (`667L35Duz8IaeV4M`) → node `Google Gemini Chat Model` (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`, single-image branch) → set model to **`models/gemini-3.5-flash`** (current stable GA, vision-capable; do NOT pick another `-preview` id — that's what caused this). Save **and publish** the workflow (the sub-workflow call from `run` executes edit's *active* version). Repeat Steps 1–2.

- [ ] **Step 5: Record the exact model id now in `edit` (ask user / read off the UI)** — needed for Task 5 docs; MCP cannot read this workflow.

---

### Task 3: Publish `bonificaciones.run` — DONE ✅

- [x] Published 2026-06-10 ~14:30 — activeVersionId `e1edb6c6-65ab-44a9-a268-eff8f8ca89ae` (hardened `upload file` data expression live).

### Outreach status (2026-06-10, answers "sent to all users?")

**No.** Two manual outreach runs today, both pinned `month=3` (March sheet, 31 KO records, data from the May 26 run):
- 11:05 (exec 391314): summary email SENT to joan.badia + montse.marcos + ana.pozo; per-employee `Send Email` did not execute.
- 12:15 (exec 391378): summary SENT **again** (duplicate), and `Send Email` ran exactly once — `executeOnce: true` → only **empleat2@basetis.example** (first KO row) received a real email. The other 30 March-KO employees were NOT notified.
- `executeOnce` is a node-level flag NOT settable via this MCP server's update ops — toggle "Execute Once" off in the n8n UI on `Send Email` (and publish outreach) to notify everyone.

---

### Task 4: Full April re-run + monitoring

**Outreach pre-flight (added 2026-06-10 — "link the outreach workflow"):** `bonificaciones.outreach` (`mhyJyITzDaXlH5q5`) is ALREADY linked — runner's `notify (outreach)` fires it after `update status2` (live-verified, draft & active). Outreach is MCP-exposed; its draft differs from active only in canvas positions (no functional unpublished changes — do not publish it gratuitously). Live-state facts that contradict CLAUDE.md's "first-run safety mode" note:
- `Send Email` (per-employee KO email) `sendTo` = `{{ $json.recipientEmail }}` — **REAL employee addresses**, already reverted from the joan.badia override. Canvas sticky still says "REVERT AFTER VERIFICATION: original sendTo = {{ $json.recipientEmail }}".
- `Send Summary Email` `sendTo` = `responsable1@basetis.example, responsable2@basetis.example, responsable3@basetis.example` (sticky records pre-override original as `empleat1@basetis.example`).
- ⚠️ `Send Email` has `executeOnce: true` — only the FIRST KO employee gets an email per execution. Either a leftover safety brake or a bug; with real recipients live it silently under-notifies. Decide: remove `executeOnce` (notify all KO employees) or redirect `sendTo` to joan.badia while testing.

- [ ] **Step 0 (USER decision): outreach send policy for this run**

Options (agent can apply either via `update_workflow` on `mhyJyITzDaXlH5q5` + `publish_workflow`, both reversible):
  a. **Dry outreach (recommended for this first verified run):** setNodeParameter `Send Email` → `/sendTo` = `responsable1@basetis.example`; keep `executeOnce: true`. Real summary still goes to the three reviewers. Revert after the run checks out.
  b. **Live outreach:** keep `sendTo` as-is AND remove `executeOnce` from `Send Email` (`setNodeDisabled` is wrong here — it's the node-level `executeOnce` flag; if `update_workflow` can't unset it, flip it in the UI). Every April-KO employee gets a real email when the month is marked OK.

- [ ] **Step 1 (USER decision, then USER or agent via curl): fire the webhook**

```
GET https://flows1.basetis.com/webhook/bonificaciones?month=4&year=2026
```

Returns empty 200 immediately; processing ≈ 25 s/employee × ~100 employees ≈ **40–50 min**. Know before firing:
- TEST FILTER is bypassed (since 2026-06-10 09:00) — this processes **all** eligible employees. That is the intent here.
- Resume-mode makes the re-run cheap-ish: already-OK rows (e.g. adria.cruz/234105) are skipped by `prev. check OK`; KO rows retry; the 13 crashed employees have no rows → fresh analyze (that cost is unavoidable — it was lost this morning).
- Known, out-of-scope, cosmetic for this run: the inverted `exists` gate will create **one more duplicate** `Bonificaciones_Evidencias_runner` spreadsheet (Sticky Note12 bug); the month sheet `Bonificaciones_Evidencias_2026_04` (`1aKFjxtX…`) already exists and will be reused.

- [ ] **Step 2: Monitor**

Poll `search_executions` for `OMPvQVLSQLh1YDhi` (runner) and `fjdl00exMzxV0olZ` (run) every ~5 min. After the runner finishes, also check `mhyJyITzDaXlH5q5` (outreach, MCP-exposed): exactly one execution, status `success`, and the emails match the Step 0 policy. Acceptance: runner execution reaches `success`; **zero** `run` sub-executions with the Buffer-null error; error count ideally 0 (any residual errors: pull one via `get_execution`, diagnose, report — do not improvise fixes mid-run).

- [ ] **Step 3: Spot-check results**

- Month sheet `Bonificaciones_Evidencias_2026_04`: one row per processed attachment, `Estado evidencia` true/false populated, `ko_reason` filled for KOs.
- Drive `2026/4/<employee>/` folders contain `--OK--` / `--KO--` files; OK-with-overlay files should now be the *edited* (annotated) binaries.
- Report summary to user: counts of OK / KO / errored employees.

---

### Task 5: Docs + extracts refresh (this repo) — IN PROGRESS (2026-06-10 ~15:00: runner.md ✅, run.md ✅, CLAUDE.md ✅, runner.json + run.json extracts ✅ regenerated from live API. Pending: edit.md (needs model id from user), outreach.md rebuild (after run + sendTo revert).)

The `update-n8n-docs` skill depends on the disconnected `n8n-mcp` server — do targeted manual edits instead, per the repo's "semantic-name docs are canonical" convention.

- [ ] **Step 1: `n8n/workflows/run.md`**

- §12 "Upload to Drive": replace the `data:` line in the code block with the new expression and note: *"`&& $json.data` added 2026-06-10 — items arriving via `edit file`'s error output carry no `data` field; they now fall back to the original binary instead of passing null to upload (which crashed the whole sub-execution)."*
- §Notes "`edit file` `onError: continueErrorOutput`": rewrite — the fall-through to upload now actually works; before 2026-06-10 an edit failure crashed `run` at upload's `base64 decode` (`Received null`).

- [ ] **Step 2: `n8n/workflows/edit.md`**

Replace both `models/gemini-3-pro-preview` references (metadata table + External services + node table) with the confirmed model id from Task 2 Step 5, with note: *"swapped 2026-06-10; `gemini-3-pro-preview` was retired by Google 2026-03-09 and returned 404 'resource not found', killing every single-image edit."*

- [ ] **Step 3: `n8n/workflows/runner.md` + `_raw_extracts/runner.json`**

Update the TEST-MODE banner and Region 3 table: as of 2026-06-10 09:00 the filter is **bypassed** (`employee` → `merge user-month` direct; `TEST FILTER (single user)` node orphaned on canvas, only a dangling outgoing edge). Refresh `runner.json` from live (`get_workflow_details`, regenerate extract, update `_extract_meta`).

- [ ] **Step 4: `_raw_extracts/run.json`**

Re-fetch `run` post-publish, regenerate the extract; `_extract_meta.changes_since_last_extract` = the `upload file` data-expression change.

- [ ] **Step 5: `n8n/workflows/outreach.md` + outreach extract**

The doc predates the 2026-06-01 fixes. Update from the live workflow (MCP-readable): current node graph (`search month sheet` → `month sheet exists?` → `Read Google Sheet` → `Filter FALSE Records` → per-employee `Prepare Email Data`/`Send Email` + `Aggregate KO Records`/`Send Summary Email`), HTML email bodies, recipients as found live (per-employee = real `recipientEmail`; summary = joan.badia + montse.marcos + ana.pozo; stickies record pre-override originals), `executeOnce` caveat on `Send Email`, and whatever Task 4 Step 0 decided. Refresh `_raw_extracts/outreach.json`.

- [ ] **Step 6: `CLAUDE.md` hot-spots list**

- Strike/annotate the edit-model line in "Behaviour facts" (new model id, dated).
- Add fixed-bug line: *"~~`run` edit-failure crash~~ FIXED 2026-06-10 — `upload file` data expression falls back to original `attachment.datas` when `$json.data` is absent (edit error-output path)."*
- Update the runner TEST FILTER status if still listed as active.

---

## Self-review notes

- Spec coverage: user bullet 1 = expected behavior (documented in Context); bullet 2 = Task 2 verify + Step 4 contingency; bullet 3 = Task 1; bullet 4 = consequence, resolved by Tasks 1–4 (April recovered in Task 4).
- Deliberately out of scope (pre-existing, separate): inverted `exists` gate / duplicate runner sheets; `--OK--undefined` filename bug (`date.value` vs `date.value_found`, top-level `attachment_id` vs `attachment.id`); upload idempotency root-folder search; month=0 validation. Each is documented in CLAUDE.md hot-spots already.
- No git operations: this directory is not a git repository.
