# `bonificaciones.attachments(user_id, month)`

Fetches a single employee's timesheet attachments and their eligible CA account list for a given month from Odoo, then emits one combined item per (attachment × accounts) pair. This is a pure **data-gathering** sub-workflow: it performs no analysis, no editing, and no Drive upload. Its output shape is designed to feed directly into `bonificaciones.analyze`.

| Field | Value |
|---|---|
| Workflow id | `5e7hycwNYIIxSzKO` |
| n8n instance | flows1.basetis.com |
| Active | yes (API reports `active: true`) |
| Archived | **yes** (`isArchived: true` — see Notes & gotchas) |
| Node count | 15 (no sticky notes present) |
| Trigger | `executeWorkflowTrigger` — invoked as a sub-workflow |
| Caller policy | `workflowsFromSameOwner` |
| Available in MCP | yes |
| Detected callers | **none** — not referenced by `bonificaciones.run` (`fjdl00exMzxV0olZ`) or any other active workflow (see Notes & gotchas) |
| Executes | nothing — leaf workflow |
| Credentials | `odooApi` (id `ieMSoXbrnEcYpgHm`, name "Odoo Producción") |
| Last updated | 2025-11-16 |
| Created | 2025-11-13 |

---

## Inputs (workflow trigger schema)

| Field | Type | Notes |
|---|---|---|
| `user_id` | number | Odoo `hr.employee.id` of the worker being validated |
| `month` | number | 1–12 |

Note: there is **no `year` input**. The `month-range` node derives the year at runtime via `$today.year`. This means the workflow always queries the current calendar year, regardless of when it is called. This differs from [`bonificaciones.run`](run.md), which takes an explicit `year` parameter.

---

## High-level flow

```
exec
  └─► check month (1 ≤ month ≤ 12)
       ├─ false ──► Stop and Error: "Bad input (month)"
       └─ true  ──► employee (Odoo hr.employee)
                         │
                         ▼
                    month-range (compute from/to dates using $today.year + month)
                         │
                         ▼
                    timesheets (Odoo hr_timesheet.sheet)
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
         attachment             timesheet lines
    (Odoo ir.attachment)   (Odoo hr_timesheet.sheet.line)
              │                     │
         attachments-user      remove duplicates (by account_id[0])
              │                     │
              │                code name (regex → code + name)
              │                     │
              │                filter CAs (drop B-LEAV-, B-2OPE-, B-1PPL-, B-TEAM-)
              │                     │
              │               aggregate-accounts
              │                     │
              │               accounts-user (set user.accounts)
              │                     │
              └──────────► merge (combineAll) ◄──┘
                               (output)
```

---

## Step-by-step logic

### 1. Input validation (`check month`)
IF `month >= 1 AND month <= 12` (strict number comparison). False branch goes to `Stop and Error` with message **"Bad input (month)"**.

### 2. Fetch employee from Odoo (`employee`)
`hr.employee.getAll` with filters:
- `benefits_ss.id = 2` (bonificaciones-eligible benefit category)
- `active = true`
- `id = {{ user_id }}`

Returns `id`, `work_email`, `display_name`. Has `alwaysOutputData: true` and `retryOnFail: true` (5 s delay). If the employee does not exist or is not eligible, no items continue and the workflow silently emits nothing.

### 3. Month range (`month-range`)
Code node, runs once per item:
```js
let year = $today.year;
let month = $("exec").item.json.month;
let from = DateTime.local(year, month, 1);
let to = from.endOf("month");
$input.item.json.from = from.toISODate();
$input.item.json.to = to.toISODate();
return $input.item;
```
Adds `from` and `to` date strings to the item. Year is always the current execution year — there is no way to query a past year's attachments via this workflow.

### 4. Fetch timesheets (`timesheets`)
`hr_timesheet.sheet.getAll` filtered by:
- `employee_id = {{ employee.id }}`
- `date_start >= from`
- `date_start < to`

Returns one item per matching timesheet sheet, each carrying only `id`. Has `alwaysOutputData: true` and `retryOnFail: true` (5 s). From here the flow splits into two parallel branches.

### 5a. Attachment branch (`attachment` → `attachments-user`)

**`attachment`** — `ir.attachment.getAll` filtered by:
- `res_id = {{ timesheets.id }}`
- `res_model = "hr_timesheet.sheet"`

Returns full attachment records with fields: `id`, `local_url`, `mimetype`, `name`, `datas` (base64 binary), `type`, `create_date`. Has `alwaysOutputData: true` and `retryOnFail: true` (5 s).

**`attachments-user`** (Set node) — reshapes each item into:
```json
{
  "attachment": { <full ir.attachment record> },
  "user":       { "id": ..., "work_email": "...", "display_name": "..." }
}
```
Pulls `user` from the `employee` node via `$("employee").item.json`.

### 5b. CA accounts branch (`timesheet lines` → `accounts-user`)

**`timesheet lines`** — `hr_timesheet.sheet.line.getAll` filtered by `sheet_id = {{ timesheets.id }}`. Returns `account_id` (Odoo many2one tuple `[id, label]`) for each line. Has `alwaysOutputData: true` and `retryOnFail: true` (5 s).

**`remove duplicates`** — deduplicates by `account_id[0]` (the numeric Odoo id), so each CA code appears at most once.

**`code name`** (Set node) — extracts `code` and `name` from the account label using:
```js
/^\[(B[\w-]+)\]\W+(.*)/.exec($json.account_id[1].trim())
// [1] → code e.g. "B-FIN-034-001"
// [2] → name e.g. "Projecte Finançat XYZ"
```

**`filter CAs`** (Filter node) — drops lines whose `code`:
- starts with `B-LEAV-` (leave)
- equals `B-2OPE-` (second-operation)
- starts with `B-1PPL-` (personal time)
- starts with `B-TEAM-` (internal team admin)

Has `alwaysOutputData: true` so the chain continues even if all CAs are filtered.

**`aggregate-accounts`** — collapses all remaining CA items into a single item: `{ accounts: [ {code, name, account_id, ...}, ... ] }`.

**`accounts-user`** (Set node) — maps the aggregated list to `user.accounts`:
```json
{ "user.accounts": [ ... ] }
```

### 6. Merge (`merge`)
`combine` / `combineAll` merge. Input 0 = `attachments-user` (one item per attachment), input 1 = `accounts-user` (one item carrying the full account list). The combineAll mode produces a cross-product: every attachment paired with the single accounts item. Output item shape:

```json
{
  "attachment": {
    "id": 12345,
    "mimetype": "image/png",
    "name": "screenshot.png",
    "datas": "<base64>",
    "type": "binary",
    "create_date": "2025-08-15 10:30:00",
    "local_url": "/web/content/12345"
  },
  "user": {
    "id": 1089,
    "work_email": "empleat@basetis.example",
    "display_name": "Nom Cognom"
  },
  "user.accounts": [
    { "code": "B-FIN-034-001", "name": "Projecte Finançat XYZ", "account_id": [42, "[B-FIN-034-001] Projecte Finançat XYZ"] },
    ...
  ]
}
```

---

## Output shape

One item per (attachment × employee) pair. All attachments for the employee's matching timesheets are emitted; each carries the employee context and the full eligible CA list.

```json
{
  "attachment": {
    "id": <number>,
    "local_url": "<string>",
    "mimetype": "<string>",
    "name": "<string>",
    "datas": "<base64 string>",
    "type": "<string>",
    "create_date": "<string>"
  },
  "user": {
    "id": <number>,
    "work_email": "<string>",
    "display_name": "<string>"
  },
  "user.accounts": [
    {
      "code": "<string>",
      "name": "<string>",
      "account_id": [<number>, "<string>"]
    }
  ]
}
```

No status, verdict, or Drive metadata — this workflow only fetches.

---

## External services

| Service | Operation | Model / Resource |
|---|---|---|
| Odoo (`odooApi` cred id `ieMSoXbrnEcYpgHm`) | Read — getAll | `hr.employee` |
| Odoo | Read — getAll | `hr_timesheet.sheet` |
| Odoo | Read — getAll | `hr_timesheet.sheet.line` |
| Odoo | Read — getAll | `ir.attachment` |

No Google Drive, no Gemini, no PDFco, no n8n data tables.

---

## Notes & gotchas

### Archived status — functional but dormant

The n8n API returns `isArchived: true` for this workflow, even though `active: true`. In n8n, archived workflows are hidden from the main UI list but still executable. **No active workflow calls this workflow** — it is not referenced by `bonificaciones.run` (`fjdl00exMzxV0olZ`), `bonificaciones.analyze` (`b9UyZmqp9XPfFvPD`), `bonificaciones.edit` (`667L35Duz8IaeV4M`), or `bonificaciones.upload` (`ii0EGyOZVrJF4Z73`). A companion workflow `bonificaciones.end_process(user,attachments)` (`dEe9FPmtr7kuK2Al`) is also archived and inactive; it may have been the intended caller.

### Probable origin — partial refactor extraction

The node graph here is nearly identical to step 1 of [`bonificaciones.run`](run.md): same Odoo models, same CA filtering logic, same field names. The likely history is that this workflow was extracted from `run` as a reusable "fetch data" step during a planned refactor where `run` would call `attachments` first, then pass the resulting items through `analyze` → `edit` → `upload`. That refactor was not completed; `run` still inlines the same logic directly. Treat this as a **refactor WIP, currently orphaned**.

### Year is hardcoded to `$today.year`

`month-range` uses `$today.year` rather than an explicit `year` parameter. This is a latent bug: invoking this workflow for month 12 in January of the following year (a plausible late-run scenario) will query the wrong year. The `run` workflow avoids this by accepting an explicit `year` input.

### `filter CAs` B-2OPE- uses `notEquals` instead of `notStartsWith`

Three of the four CA exclusion conditions use `notStartsWith`; `B-2OPE-` uses `notEquals`. This means only the exact string `"B-2OPE-"` is excluded, not e.g. `"B-2OPE-001"`. This is almost certainly a bug — the code in `bonificaciones.run` uses `notStartsWith` consistently for all four prefixes. If this workflow is ever activated, that condition should be corrected.

### No `year` in output

The output item does not include a `year` field. A caller that feeds this output into `bonificaciones.upload` would need to inject `year` separately (or derive it from `create_date`).

### `alwaysOutputData` on Odoo nodes

All four Odoo nodes have `alwaysOutputData: true`. This means the merge and downstream nodes will still fire even if an employee has no timesheets or no attachments — the chain won't stall, but the `merge` (combineAll) will produce an empty cross-product, which is effectively a no-op.

### Pin data present

The workflow has a pinned test input on `exec`: `{ user_id: 1089, month: 8 }`. This was left from development testing and is harmless, but a live caller should not rely on it.

---

## Layout (sticky-note grouping)

No sticky notes are present in this workflow. Approximate conceptual grouping by x-position:

| x range | Nodes |
|---|---|
| -432 to -208 | Input / validation — `exec`, `check month`, `Stop and Error` |
| 16 to 464 | Employee + date range — `employee`, `month-range`, `timesheets` |
| 688 to 1360 | CA accounts pipeline — `timesheet lines`, `remove duplicates`, `code name`, `filter CAs` |
| 1584 to 1808 | Attachment + accounts assembly — `attachment`, `aggregate-accounts`, `attachments-user`, `accounts-user` |
| 2032 | Output merge — `merge` |
