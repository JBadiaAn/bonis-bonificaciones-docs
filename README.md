# BONIS — Bonificaciones SS document-validation pipeline (documentation)

> **What this repo is.** Living documentation + structural extracts for the `bonificaciones.*` n8n workflow suite that automates *Bonificaciones a la Seguridad Social* evidence validation. **There is no application code here** — the workflows live on a self-hosted n8n instance; this repo documents them so anyone can understand, audit, operate, or rebuild the suite.

> **⚠️ Public, scrubbed copy.** Employee emails are placeholders (`*@basetis.example`) and Google Drive ids are redacted (`<DRIVE_*>`). n8n workflow ids are kept (inert without credentials). The internal source of truth lives elsewhere; treat ids/links here as illustrative.

## What's in here

| Path | Contents |
|---|---|
| `n8n/workflows/*.md` | **Canonical** per-workflow docs: node graph, prompts, I/O shape, gotchas. Start here. |
| `_raw_extracts/*.json` | Condensed structural extracts (key nodes, connections, expressions) regenerated from the live workflows — for diffing. |
| `docs/manual-funcional-bonificaciones.md` + `.pdf` | Operations manual for the **functional team** (reviewers): calendar, the Excel, the email-approval flow, relaunching, troubleshooting. |
| `docs/` PDF | Basetis-styled functional manual (regenerate with the `basetis-pdf` skill). |
| `CLAUDE.md` | Project instructions + the live "known bugs / hot spots" log. The fastest orientation to the suite's quirks. |
| `tasks/todo.md` | Running engineering log (incident fixes, decisions, deferred improvements). |
| `.claude/` | Claude Code assets: the `n8n-workflow-engineer` agent and the `update-n8n-docs` skill used to maintain this documentation. |

## Clone and go

```bash
git clone https://github.com/JBadiaA/bonis-bonificaciones-docs.git
cd bonis-bonificaciones-docs

# To edit/inspect the live workflows via MCP (optional — docs are readable standalone):
#   open .mcp.json and replace <YOUR_N8N_API_JWT> with your own n8n API key
#   (generated in n8n under Settings > n8n API). Do NOT commit a real key.
```

Read [`CLAUDE.md`](CLAUDE.md) first (orientation + hot spots), then the workflow docs in `n8n/workflows/`. The per-workflow `.md` files are canonical; the README sections below are a higher-level map and may lag the individual docs after an incident.

> **Doc freshness:** the per-workflow docs and `tasks/todo.md` carry the most recent state (the suite saw heavy fixes in June 2026 — loop fix, employee-filter expansion, outreach approval gate, single-pass cron). The overview tables further down this README predate that and are kept for context — defer to the workflow docs where they disagree.

---


n8n workflow suite that validates *Bonificaciones a la Seguridad Social* evidence: employees attach proof-of-work screenshots / PDFs / archives to their monthly timesheet in Odoo, and these workflows OCR + cross-check the attachments against the employee's project (CA) assignments, annotate ambiguous evidence, and archive everything to Google Drive with a verdict embedded in the filename.

**n8n instance:** `flows1.basetis.com` (self-hosted).
**Folder:** project `pMfqqRQs2QVtKEiA`, folder `gxBaCAiTfXugAd36`.
**Last audit:** 2026-05-21.

---

## The active pipeline

| Workflow | Role | Doc |
|---|---|---|
| `bonificaciones.runner` | External entrypoint. Webhook-triggered (`GET /webhook/bonificaciones?month=&year=`). Fetches eligible employees from Odoo, then iterates them in a `splitInBatches` loop, calling `run` once per employee. Maintains per-month ledger sheets in Google Drive. | [runner.md](n8n/workflows/runner.md) |
| `bonificaciones.run(user_id, month, year)` | Orchestrator. One call per (employee × month). Iterates timesheet attachments, consults the data-table cache, calls analyze, optionally edits, then uploads. | [run.md](n8n/workflows/run.md) |
| `bonificaciones.analyze(user, attachment)` | Asks Gemini whether the attachment shows the employee's name/email, a date in range, and one of their CA codes/project names. Returns `status`, `ko_reason`, and a `missing` flag. | [analyze.md](n8n/workflows/analyze.md) |
| `bonificaciones.edit(data, mimetype, text, filename)` | Overlays a text annotation on the file (image via Gemini 3 Pro + ImageMagick for negative-space detection, PDF via PDFco, archive by decompress → per-file edit → recompress). | [edit.md](n8n/workflows/edit.md) |
| `bonificaciones.upload(filename, data, path)` | Idempotent Google Drive write: creates or updates a file at a year/month/employee path under a fixed root. | [upload.md](n8n/workflows/upload.md) |
| `bonificaciones.outreach(month, year)` | Activated 2026-05-21. Called fire-and-forget by `runner` after `update status2`. Reads the month's `Bonificaciones_Evidencias_<year>_<MM>` sheet from Drive, filters `Estado evidencia = false` rows, emails the affected employee per row and a reviewer summary. **First-run safety active:** both `sendTo` fields temporarily redirected to `responsable1@basetis.example`. | [outreach.md](n8n/workflows/outreach.md) |

All but `runner` are sub-workflows. Cron / humans hit `runner`; everything downstream is `executeWorkflowTrigger`-only.

### Dormant / orphan workflows in the same folder

These exist in the project folder but are not part of the live pipeline. They are documented for completeness — re-enabling any of them requires careful audit.

| Workflow | Status | Doc |
|---|---|---|
| `bonificaciones.attachments(user, month)` | Inactive, archived, no caller. Appears to be an aborted refactor extracting step 1 of `run` into a reusable sub-workflow. Has its own bugs (`year` hardcoded to `$today.year`, `B-2OPE-` filter uses `notEquals`). | [attachments.md](n8n/workflows/attachments.md) |
| `bonificaciones.prune` | Inactive, never executed. **Dangerous**: cron-scheduled job that permanently deletes any Drive file absent from a reference sheet — no age gate, no Trash. | [prune.md](n8n/workflows/prune.md) |
| `bonificaciones.end_process(user, attachments)` | Inactive, archived, single-node stub. Same-day creation/archive (2026-11-16). | [end_process.md](n8n/workflows/end_process.md) |

---

## End-to-end data flow

```
cron / human
   │
   │ HTTP GET /webhook/bonificaciones?month=&year=
   ▼
┌────────────────────────────────────────────────────┐
│ bonificaciones.runner                              │
│                                                    │
│ a. fetch employees where                           │
│      benefits_ss.id = 2 AND active = true          │
│ b. splitInBatches → per employee:                  │
│      ─────────────────────────────────────────┐    │
│      ▼                                         │    │
│ c. ──────► bonificaciones.run(user_id,        │    │
│            month, year) [waitForSubWorkflow]  │    │
│                                                │    │
│ d. write row to per-month Google Sheet ledger │    │
│      (separate Drive root)                    │    │
│                                                │    │
│ e. (after loop) update status2 → "OK"          │    │
│ f. ──────► bonificaciones.outreach(month, year)│    │
│            [fire-and-forget]                   │    │
└────────────────────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────┐
│ bonificaciones.run                                 │
│                                                    │
│ 1. fetch employee + timesheet sheets               │
│    + attachments + CA accounts (Odoo)              │
│ 2. for each attachment:                            │
│      check data-table cache (bonificaciones.tmp)   │
│      ──────────────────────────────────────┐       │
│      ▼                                      │       │
│ 3. ──────► bonificaciones.analyze (Gemini 2.5 Pro) │
│            returns {status, ko_reason,             │
│                     missing, fields...}            │
│                                                    │
│      if missing && status:                         │
│ 4. ──────► bonificaciones.edit (Gemini 3 Pro       │
│            + ImageMagick + PDFco)                  │
│            returns edited base64                   │
│                                                    │
│ 5. ──────► bonificaciones.upload (Google Drive)    │
│            returns {id, webViewLink}               │
│                                                    │
│ 6. upsert verdict row in bonificaciones.tmp        │
│      (id KNIh7zA43LnUQvgw)                         │
└────────────────────────────────────────────────────┘
```

Note: the `edit` step runs on **approved** attachments with implied fields (`status=true && missing=true`), to overlay the inferred info before archiving. Rejected attachments (`status=false`) skip `edit` and upload as-is with a `KO` suffix.

---

## What gets archived in Drive

Folder layout (relative to root `<DRIVE_EVIDENCE_ROOT>`):

```
<year>/<month>/<employee display_name>/
   <date>--<name>--<CA>--OK--<attachment_id>      ← analysis passed
   <year>-<month>--<display_name>--KO--<attachment_id>   ← analysis failed
```

The filename suffix encodes the verdict (OK / KO) and the originating Odoo attachment id. Re-runs of the same attachment overwrite a same-named file in place (search → update via Drive API); a *different* outcome lands as a separate file because the encoded name changes.

---

## External services

| Service | Used by | Notes |
|---|---|---|
| Odoo (`odooApi` credential) | runner, run | runner reads `hr.employee` to enumerate eligible employees. run reads `hr_timesheet.sheet`, `hr_timesheet.sheet.line`, `ir.attachment`. No writes from any BONIS workflow. |
| Google Gemini (`googlePalmApi`) | analyze, edit | analyze: `models/gemini-2.5-pro` (both single-file and archive branches). edit: `models/gemini-3-pro-preview` for vision-based negative-space detection (image branch only). |
| PDFco (`pdfcoApi`) | edit | PDF text overlay (upload → info → add text → fetch). PDFco scratch space expires after 24h. |
| Google Drive (`googleDriveOAuth2Api`) | runner, upload | upload uses root `<DRIVE_EVIDENCE_ROOT>` (evidence files) + helper workflow `lib.resolve-path-google-drive` (`55Xpc6YXlU5I0699`) for path → folder-id resolution. runner uses a separate root `<DRIVE_TRACKING_FOLDER>` for per-month ledger sheets. |
| n8n Data Table | run | `bonificaciones.tmp` (id `KNIh7zA43LnUQvgw`, project `pMfqqRQs2QVtKEiA`) — stores per-attachment verdict so subsequent runs skip already-OK ones (see "Known issues" below). |

---

## Eligibility filtering

`run` excludes timesheet lines whose CA code starts with any of:

- `B-LEAV-` (leaves)
- `B-2OPE-` (second-operation work)
- `B-1PPL-` (personal time)
- `B-TEAM-` (internal team admin)

…because those CAs aren't billable to Bonificaciones SS.

Employee-level pre-filter (`benefits_ss.id = 2 AND active = true`) is applied by **`runner`** before it enters the per-employee loop, not by `run`.

---

## Verdict semantics

The `analyze` workflow returns three signals that `run` uses to decide what happens next:

| `status` | `missing` | run's behavior |
|---|---|---|
| true | false | Upload original, mark OK in data table. |
| true | true | Run `edit` to overlay the inferred info on the file, then upload the **edited** version, mark OK. |
| false | * | Run `edit` (overlay diagnostic text), upload, mark KO with `ko_reason`. |

`ko_reason` is a Catalan-language string like `"No s'ha trobat: correu o nom del treballador, data"` — concatenated from the fields that came back `not_found`.

---

## Known issues (2026-05-21 audit)

Surfaced during the parallel doc refresh — none are fixed in the live workflows. Treat as caveats when reasoning about behaviour and as candidates when planning fixes. Per-workflow detail lives in each doc; the canonical bug catalogue is in [CLAUDE.md](CLAUDE.md#known-bugs--hot-spots-do-not-regress-these-when-editing).

- ~~**`run` cache gate is inverted**~~ **FIXED 2026-05-21.** `prev. check OK` now correctly skips already-OK attachments and passes new + KO ones to `analyze`. Resume-mode is live.
- **`upload` idempotency leaks across sub-folders** — Drive `in parents` is not recursive but search filters by root, so existing files in `<year>/<month>/<employee>/` get duplicated instead of updated.
- **`analyze` archive branch output asymmetry** — emits `date.value`, while `run` reads `date.value_found` (`undefined` for archive paths). Multi-CA employees only have their first CA checked in-prompt.
- **`runner` per-month sheet creation** is flagged broken by an in-workflow sticky note; Gmail notification is disabled with an empty body.
- **`prune` is permanently destructive** — `deletePermanently: true`, no age gate, never executed. Do not enable without auditing the reference sheet first.

---

## File-layout convention used in this repo

```
BONIS/
├── README.md                       ← this file
├── n8n/
│   └── workflows/
│       ├── runner.md      ← active webhook entry
│       ├── run.md         ← orchestrator
│       ├── analyze.md     ← Gemini OCR + cross-check
│       ├── edit.md        ← text overlay
│       ├── upload.md      ← Drive write
│       ├── attachments.md ← orphan WIP (archived)
│       ├── prune.md       ← inactive cron job (dangerous)
│       ├── outreach.md    ← inactive WIP
│       └── end_process.md ← inactive stub
└── _raw_extracts/                  ← stripped-down JSON of each live workflow
    └── <one .json per .md above>
```

The `_raw_extracts/` directory holds the structural JSON for each workflow (nodes + parameters + connections, with sticky-note metadata kept). Useful for diffing future changes against — refresh by re-fetching from the n8n MCP and re-running the same extraction script.

---

## Refresh the docs

When any of these workflows changes, re-fetch the live state via the n8n MCP and overwrite the corresponding `.md` and `.json`. The `update-n8n-docs` skill can do this in one shot. From within this directory:

```
update-n8n-docs <workflow-id> --instance flows1
```

…or do it manually by calling `n8n_get_workflow` with `mode=full`, re-running the Python extraction (see `_raw_extracts/` for the shape), and rewriting the markdown.
