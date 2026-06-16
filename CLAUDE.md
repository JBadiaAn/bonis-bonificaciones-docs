# BONIS — Claude Code project instructions

This is a **docs-only project** describing the `bonificaciones.*` n8n workflow suite on `flows1.basetis.com`. There is no application code, no backend, no frontend — only markdown documentation in `n8n/workflows/` and JSON extracts in `_raw_extracts/`. See [README.md](README.md) for the suite overview and [n8n/workflows/runner.md](n8n/workflows/runner.md) for the external entrypoint.

---

## The workflows at a glance

| Workflow | n8n id (flows1) | Active | Trigger | Doc |
|---|---|---|---|---|
| `bonificaciones.runner` | `OMPvQVLSQLh1YDhi` | **yes** | webhook `GET /webhook/bonificaciones?month=&year=` | [runner.md](n8n/workflows/runner.md) |
| `bonificaciones.run(user_id, month, year)` | `fjdl00exMzxV0olZ` | **yes** | `executeWorkflowTrigger` — called by `runner` | [run.md](n8n/workflows/run.md) |
| `bonificaciones.analyze(user, attachment)` | `b9UyZmqp9XPfFvPD` | **yes** | `executeWorkflowTrigger` — called by `run` | [analyze.md](n8n/workflows/analyze.md) |
| `bonificaciones.edit(data, mimetype, text, filename)` | `667L35Duz8IaeV4M` | **yes** | `executeWorkflowTrigger` — called by `run` | [edit.md](n8n/workflows/edit.md) |
| `bonificaciones.upload(filename, data, path)` | `ii0EGyOZVrJF4Z73` | **yes** | `executeWorkflowTrigger` — called by `run` | [upload.md](n8n/workflows/upload.md) |
| `bonificaciones.attachments(user, month)` | `5e7hycwNYIIxSzKO` | no (archived) | `executeWorkflowTrigger` — **orphan**, no caller | [attachments.md](n8n/workflows/attachments.md) |
| `bonificaciones.prune` | `W8zTS92PbN0ToY84` | no | cron (weekly) — **dangerous if re-enabled** | [prune.md](n8n/workflows/prune.md) |
| `bonificaciones.outreach(month, year)` | `mhyJyITzDaXlH5q5` | **yes** | `executeWorkflowTrigger` (phase 1 — called by `runner`, fire-and-forget) + webhook `GET /webhook/bonificaciones-outreach-approve` (phase 2 — human approval button) | [outreach.md](n8n/workflows/outreach.md) |
| `bonificaciones.end_process(user, attachments)` | `dEe9FPmtr7kuK2Al` | no (archived) | none — single-node stub | [end_process.md](n8n/workflows/end_process.md) |

**External entrypoint is `runner`, not `run`.** Cron / humans hit the webhook; `runner` iterates eligible employees in a `splitInBatches` loop and calls `run` once per employee with `waitForSubWorkflow: true`. The previous claim in this file (and in the README diagram) that `run` is the only entrypoint was wrong.

There is a second hardcoded Drive root — `<DRIVE_TRACKING_FOLDER>` — used by `runner` for per-month ledger sheets, separate from the evidence root `<DRIVE_EVIDENCE_ROOT>` used by `upload`.

Persistent state lives in:
- **Odoo** (`odooApi` credential) — `hr.employee`, `hr_timesheet.sheet`, `hr_timesheet.sheet.line`, `ir.attachment`. Read-only.
- **n8n Data Table** `bonificaciones.tmp` (id `KNIh7zA43LnUQvgw`) — per-attachment verdicts so completed work isn't reprocessed.
- **Google Drive** — folder tree under root `<DRIVE_EVIDENCE_ROOT>`, layout `<year>/<month>/<employee display_name>/<encoded-filename>`. Path → folder-id resolution is delegated to helper workflow `lib.resolve-path-google-drive` (`55Xpc6YXlU5I0699`), called by `upload`.

### Behaviour facts that affect editing

- **Models**: `analyze` uses `models/gemini-2.5-pro` on both branches (single-file and archive); `edit`'s image-branch vision model was hand-swapped 2026-06-10 (exact id pending confirmation in the UI; `models/gemini-3.5-flash` was the recommendation) after the previous `models/gemini-3-pro-preview` was retired by Google on 2026-03-09 and started returning 404, crashing every single-image edit. **Avoid `-preview` model ids — they sunset and this suite has no failure alerting.** PDF overlay goes via PDFco (scratch space expires after 24h).
- **Employee filter**: `runner` AND `run` both pre-filter by `benefits_ss.id in [2, 41, 42, 43, 44] AND active = true` (expanded 2026-06-10; was `= 2`). Id 2 = "Bonificació I+D"; 41/42/44 = duplicate "Bonificació I+D+i" tags; 43 = "I+D+I" typo variant — all in `basetis.options.list.values` and all in use (~205 eligible employees). Keep both filters in sync, or `run` silently no-ops for employees `runner` dispatches.
- **CA-code exclusions**: `run` skips timesheet lines whose CA code starts with `B-LEAV-`, `B-2OPE-`, `B-1PPL-`, or `B-TEAM-` (non-billable to Bonificaciones SS).
- **Verdict semantics**: `analyze` returns `{status, missing, ko_reason}` — `status=true, missing=false` uploads original as OK; `status=true, missing=true` overlays inferred info then uploads as OK; `status=false` skips `edit` and uploads as-is with a KO suffix. Full table in [README.md](README.md#verdict-semantics).

### Known bugs / hot spots (do not regress these when editing)

Surfaced during the 2026-05-21 doc refresh and the 2026-06-10 incident session. Touch the relevant node only when you know what you're doing, and verify the doc still matches after any change.

- ~~**`run` cache gate is inverted**~~ **FIXED 2026-05-21.** `prev. check OK` now uses `boolean.notEquals true` (loose typeValidation) — items where `status !== true` (new, KO, or missing row) pass through to analysis; already-OK items are dropped. Resume-mode is now correct.
- ~~**`runner` loops over users "infinitely"**~~ **FIXED 2026-06-10 (`Limit3`).** Root cause was never a circular edge: `merge user-month` fed the full employee list into `search month sheet` (one Drive search per item → 107 identical results), and `out user-month3`'s combineAll cross-joined them into 107 × 107 = 11,449 loop items (evidence: executions 375428 May, 390749 June). A keep-first-1 `Limit3` between `merge user-month` and `search month sheet` collapses the sheet branch to one item. See [runner.md](n8n/workflows/runner.md).
- ~~**`run` edit-failure crash (`Received null` in upload)**~~ **FIXED 2026-06-10.** `upload file`'s data expression now has an `&& $json.data` guard: items arriving via `edit file`'s error output (no `data` field) fall back to the original `attachment.datas` instead of passing null into `bonificaciones.upload`'s `base64 decode`. A failed edit now degrades to uploading the un-annotated original.
- **`upload` idempotency is broken across sub-folders** ([upload.md](n8n/workflows/upload.md)). Search-existing-file filters by the root folder ID, but Drive `in parents` is not recursive — files already placed in `<year>/<month>/<employee>/` won't be found and get re-created instead of updated.
- **`run` field name discrepancy** ([run.md](n8n/workflows/run.md)). OK-branch filename uses `attachment_id` (top-level); KO-branch / `edit` / data-table upsert use `attachment.id` (nested). Same item, two access paths — they may diverge.
- **`run` `needs edit` condition is `missing === true AND status === true`** ([run.md](n8n/workflows/run.md)) — `edit` runs on *approved* attachments with implied fields, not rejected ones. The pre-refresh doc had this backwards; verify your mental model before changing it.
- **`analyze` output asymmetry** ([analyze.md](n8n/workflows/analyze.md)). Single-file path emits `date.value_found`; archive path emits `date.value`. `run` reads `date.value_found`, so archive attachments see `undefined`.
- **`analyze` archive prompt only checks `accounts[0]`** — employees with multiple CAs rely entirely on post-loop inference for the rest.
- **`runner` known-broken regions** ([runner.md](n8n/workflows/runner.md)). The Gmail-send node is disabled with an empty body; sticky notes 12/14/15/16 flag the per-month sheet creation logic as broken (creates a new sheet on every execution instead of reusing). `month=0` is accepted (condition `>= 0`).
- **`prune` is live-explosive** ([prune.md](n8n/workflows/prune.md)). `deletePermanently: true`, no Trash, no age gate, no pattern filter. Deletes any Drive file *not* in `sheet.bonificaciones.evidencias`. Never run yet. **Do not activate without auditing the reference sheet first.**
- **`edit` PDF branch typo `base65`** (cosmetic) and prompt math inconsistency (system says `width = lineLength * fontSize * 0.6`, user says `* 0.7`).
- **`outreach` has a human approval gate (since 2026-06-10)** ([outreach.md](n8n/workflows/outreach.md) — rebuilt, current). Phase 1 (called by runner) sends ONLY the reviewer summary (joan.badia + montse.marcos + ana.pozo) with an approval button; phase 2 (`GET /webhook/bonificaciones-outreach-approve?month=&year=`, `ignoreBots: true`) re-reads the month sheet at click time and emails every remaining-KO employee at their REAL address (no `executeOnce` — one email per KO row; each click re-sends). **Never wire phase 1 directly to `Send Email`** — that bypasses the gate. Month-name rendering uses `[...][month - 1]`; a `- 2` off-by-one briefly shipped 2026-06-10 (March email said "Febrer") — don't reintroduce it. Functional team manual: `docs/Manual_Funcional_Bonificaciones.pdf`.
- **`attachments` and `end_process` are archived orphan WIP** — appear to be an aborted refactor extracting step 1 of `run` and an end-of-run notification hook. Don't reference them from new work without first wiring them up.

---

## How to work on this project

### Reading / explaining a workflow
Start with the matching `n8n/workflows/<name>.md`. Each doc covers the node graph, prompts (for Gemini-based steps), output shape, external services, and gotchas. The `_raw_extracts/<name>.json` files hold the structural JSON for diffing.

### Editing a live workflow
Delegate to the **`n8n-workflow-engineer`** agent — it has the full n8n MCP toolset wired up and knows the failure-mode quirks. After a successful edit it will return `INVOKE update-n8n-docs FOR <workflow-id>`; the orchestrator (you) then invokes the `update-n8n-docs` skill and merges the result.

Never edit a workflow without first calling `n8n_get_workflow` — n8n state drifts and stale assumptions cause silent corruption.

### Refreshing docs from the live workflow

**The semantic-name docs (`run.md`, `analyze.md`, `edit.md`, `upload.md`) are canonical.** The `update-n8n-docs` skill writes to `n8n/workflows/<workflow-id>.md` — treat that file as a working snapshot, port the relevant changes into the matching semantic-name doc, then delete the snapshot. Do not check `<id>.md` files into the repo.

Also refresh `_raw_extracts/<name>.json` when the workflow structure changes — those files are regenerated from the live workflow, never hand-edited. Re-fetch via `n8n_get_workflow` (mode=full) and re-run the extraction script.

### Common MCP operations

All `n8n-mcp` calls hit `flows1`. The ones you'll reach for repeatedly:

- `n8n_get_workflow` with `mode: "full"` — required before any edit
- `n8n_executions` — recent runs, status, failure reasons
- `n8n_workflow_versions` — diff against prior revisions
- `n8n_validate_workflow` — sanity-check before pushing changes
- `n8n_update_partial_workflow` — preferred over `n8n_update_full_workflow` when changing a handful of nodes

### MCP servers
`.mcp.json` exposes:
- `n8n-mcp` → `https://flows1.basetis.com/api/v1` — covers all four BONIS workflows. **If this server isn't connected in a session**, the official `claude.ai n8n (2)` server (`mcp__claude_ai_n8n_2__*` tools) also reaches flows1 — but only workflows with `availableInMCP: true` in their settings (`runner`, `run`, `outreach` yes; `edit` no). Its `update_workflow` edits the DRAFT; `publish_workflow` is required to make changes live, and node-level flags (`executeOnce`, `alwaysOutputData`, `onError`) are not settable through it.
- `n8n-cloud` → `https://basetis-ia.app.n8n.cloud/api/v1` — not used by BONIS today, kept for parity
- `context7`, `memory`, `chrome-devtools` — generic helpers

API keys live inside `.mcp.json` (project-scoped). **Do not commit `.mcp.json` to a public repo without scrubbing the JWTs first.**

---

## Conventions for new docs

- File one `.md` per workflow under `n8n/workflows/`.
- Top of file: metadata table (id, instance, active, node count, trigger, credentials, callers / callees).
- Then: inputs, high-level ASCII flow, step-by-step logic, output shape, prompts (if any), external services, notes & gotchas, sticky-note layout.
- Cite sibling workflows via relative markdown links (e.g. `[bonificaciones.analyze](analyze.md)`).
- Never paste credentials, JWT tokens, or webhook secrets. Reference credentials by id and type only.

---

## Things this project explicitly does **not** include

- No Odoo nodes are modified by these workflows — they only read. The `swap-odoo-credentials` skill from `Chatbot_Basetis` does not apply here.
- No backend service, no frontend. The ping-pong webhook protocol from `Chatbot_Basetis` is irrelevant.
- No tests. Validation is run-via-cron + manual Drive inspection.
