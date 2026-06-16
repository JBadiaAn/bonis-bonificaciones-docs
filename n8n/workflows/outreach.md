# `bonificaciones.outreach(month, year)`

Notifies the outcome of a monthly bonificaciones run. **Two-phase design with a human approval gate** (rebuilt 2026-06-10): phase 1 (called by [`bonificaciones.runner`](runner.md)) sends the reviewers a KO summary with an approval button; phase 2 (a webhook the button points at) re-reads the month sheet *at click time* and emails every remaining-KO employee individually.

| Field | Value |
|---|---|
| Workflow id | `mhyJyITzDaXlH5q5` |
| n8n instance | flows1.basetis.com |
| Active | yes (versionId `1f52fbc4-c0dd-4939-91ab-ace67f1fec69`, 2026-06-10) |
| Node count | 16 (15 functional + 1 sticky note) |
| Triggers | `executeWorkflowTrigger` (phase 1, passthrough) **and** `webhook` GET `/webhook/bonificaciones-outreach-approve` (phase 2) |
| Credentials | `gmailOAuth2` (`fSiqhTVfG7VmxglY`, basetis.ia), `googleDriveOAuth2Api` (`sNNtRUMJ1e7lA1vA`), `googleSheetsOAuth2Api` (`Qw7YEXqXjNutXTEQ`) |
| Callers | [`bonificaciones.runner`](runner.md) → `notify (outreach)` (fire-and-forget, after month marked OK); humans via the approval button |
| Callees | none |
| MCP | `availableInMCP: true` |

---

## Inputs

**Phase 1** (`Execute Workflow Trigger`, `inputSource: passthrough`) — called by `runner` with:

| Field | Type | Notes |
|---|---|---|
| `month` | number | Month processed by the run (1–12) |
| `year` | number | Full year |

**Phase 2** (`approve webhook`) — HTTP GET query params:

| Query param | Notes |
|---|---|
| `month`, `year` | Injected into the button link by phase 1. Cast with `Number(...)` in `approve month-year`; a malformed/param-less link fails closed (the Set node rejects `NaN`) and sends nothing. |

---

## High-level flow

```
PHASE 1 — summary + approval button (automatic, per run)

Execute Workflow Trigger (month, year)
  └─► search month sheet (Drive: Bonificaciones_Evidencias_<year>_<MM>)
        └─► month sheet exists?
              ├─ false ─► no sheet found (noOp, end)
              └─ true ──► Read Google Sheet (all rows)
                            └─► Filter FALSE Records (Estado evidencia === false)
                                  └─► Aggregate KO Records (→ koRecords[])
                                        └─► Send Summary Email
                                            (reviewers + KO table + APPROVE BUTTON)

PHASE 2 — individual emails (manual, button click)

approve webhook (GET ?month=&year=)
  └─► approve month-year (Number cast; NaN ⇒ fail closed)
        └─► search month sheet (approve)   ← re-reads Drive at click time
              └─► Read Google Sheet (approve)
                    └─► Filter FALSE (approve)
                          └─► Prepare Email (approve)
                                └─► Send Email  (one per KO row, REAL recipients)
```

---

## Step-by-step logic

### Phase 1 — reviewer summary

| Node | Action |
|---|---|
| `search month sheet` | Drive `fileFolder.getAll`, query `Bonificaciones_Evidencias_<year>_<MM>` (zero-padded) in folder `<DRIVE_TRACKING_FOLDER>`, limit 1, `alwaysOutputData: true`. |
| `month sheet exists?` | IF `$json.id` notEmpty (loose). False → `no sheet found` (noOp). |
| `Read Google Sheet` | Reads all rows of the found sheet (documentId from the search, `gid=0`). |
| `Filter FALSE Records` | Keeps rows with `Estado evidencia === false` (strict boolean, conditions v3). |
| `Aggregate KO Records` | `aggregateAllItemData` → single item with `koRecords[]`. Zero KO rows ⇒ no item ⇒ no summary email. |
| `Send Summary Email` | Gmail to `responsable1@basetis.example, responsable2@basetis.example, responsable3@basetis.example`. Subject `Bonificacions: Resum d'evidencies KO - <MonthName> <year>` (month name = `[...catalan months][month - 1]`). Body: count + table (`#`, `Correu`, `Motiu KO`) + **green approval button** linking `https://flows1.basetis.com/webhook/bonificaciones-outreach-approve?month=<month>&year=<year>` + warning that each click re-sends. `executeOnce: true` (harmless: input is always 1 aggregated item). |

**Phase 1 sends nothing to employees.** The old per-employee path (`Prepare Email Data` → old `Send Email`) was removed 2026-06-10.

### Phase 2 — approved individual sends

| Node | Action |
|---|---|
| `approve webhook` | GET, path `bonificaciones-outreach-approve`, `ignoreBots: true` (blocks email-scanner prefetch "clicks"; browsers pass). Responds immediately ("Workflow got started"). |
| `approve month-year` | Set: `month = Number(query.month)`, `year = Number(query.year)` (typed number). Missing/garbage params → `NaN` → node errors → **fail closed, zero emails** (verified: execution 391690). |
| `search month sheet (approve)` → `Read Google Sheet (approve)` → `Filter FALSE (approve)` | Same chain as phase 1 but re-executed **at click time** — rows corrected to TRUE during review are excluded from the send. No exists-IF here: if the sheet is missing the search returns nothing and the chain just stops. |
| `Prepare Email (approve)` | Set: `recipientEmail = Correo`, `reason = ko_reason`, `month`/`year` from `approve month-year`. |
| `Send Email` | Gmail to `{{ $json.recipientEmail }}` (**real employee address**), **no `executeOnce`** → one email per KO row. Subject `Acció requerida: Estat de l'evidència - FALS (<MonthName> <year>)`. HTML body (Catalan): KO reason, evidence requirements (worker name, date, CA/project; no ZIP/RAR), correction instructions. Sender name "Bonificacions", credential `fSiqhTVfG7VmxglY`. Recreated 2026-06-10 (the previous node had `executeOnce: true` — it emailed only the FIRST KO employee — plus a dry-run redirect to joan.badia). |

---

## Output

No structured output. Observable effects:
- **Phase 1:** one summary email to the three reviewers (only if ≥1 KO row exists).
- **Phase 2:** one email per KO row *as of click time*; clicking N times sends N times (idempotence is on the humans — the summary email warns about this).

---

## External services

| Service | Node(s) | Operation |
|---|---|---|
| Google Drive | `search month sheet`, `search month sheet (approve)` | Find the month sheet by canonical name |
| Google Sheets | `Read Google Sheet`, `Read Google Sheet (approve)` | Read all rows |
| Gmail (`fSiqhTVfG7VmxglY`) | `Send Summary Email`, `Send Email` | Reviewer summary / per-employee KO notices |

---

## Notes & gotchas

- **The button is the only path to employee emails.** Runner completion alone never emails employees. Don't re-wire phase 1 to `Send Email` — that would bypass the human gate.
- **Phase 2 re-reads the sheet at click time.** Reviewers fix false KOs (set `Estado evidencia` to TRUE) *before* clicking; those rows are then excluded. This is the documented review workflow (see `docs/Manual_Funcional_Bonificaciones.pdf`).
- **Each click re-sends.** No send-ledger exists. If duplicate sends become a problem, add a `sent_at` column upsert per row in phase 2 and filter on it.
- **Anyone with the link can trigger the send** — same trust model as the runner's rerun HYPERLINK. `ignoreBots` mitigates scanner prefetch; don't forward the summary email outside the team.
- **Month-name math is `[month - 1]`** (1-indexed month → 0-indexed Catalan array) in both subjects and the summary body. A `- 2` off-by-one briefly shipped on 2026-06-10 (a March email rendered "Febrer") — don't reintroduce it. Month displayed always equals the month of the data, because both derive from the same input parameter.
- **Two phases share no nodes.** The (approve)-suffixed chain is a deliberate duplicate: phase-1 nodes reference `$('Execute Workflow Trigger')`, which doesn't exist in webhook executions. Keep the duplication.
- **Zero-KO months are silent**: `Aggregate KO Records` emits nothing on empty input, so no summary goes out. If a "0 KOs — all good" confirmation is ever wanted, that's a deliberate change.
- **History:** 2026-06-01 rebuild introduced the sheet-driven design (Drive lookup → Filter FALSE → emails). 2026-06-10 added the approval gate, fixed the month off-by-one, and removed the dry-run safety overrides (obsolete — the gate replaces them). Earlier "first-run safety mode" notes in this doc and CLAUDE.md are superseded.

---

## Sticky-note layout

| Sticky | Content |
|---|---|
| `Sticky Note Approval Flow` | Documents the two-phase approval design, the click-time re-read, and the re-send-per-click caveat. |
