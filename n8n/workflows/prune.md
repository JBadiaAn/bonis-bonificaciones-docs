# `bonificaciones.prune`

> **Status: INACTIVE**
> This workflow has never been executed (no execution history as of 2026-05-21) and is currently disabled (`active: false`). Do not re-enable without understanding why it was deactivated — see [Notes & gotchas](#notes--gotchas) below.

| Field | Value |
|---|---|
| Workflow id | `W8zTS92PbN0ToY84` |
| n8n instance | flows1.basetis.com |
| **Active** | **NO** |
| Node count | 13 (no sticky notes) |
| Trigger | `scheduleTrigger` — weekly (every 1 week, default weekday/time) |
| Credentials | `googleDriveOAuth2Api` (`sNNtRUMJ1e7lA1vA`, `automation@basetis.example`), `googleSheetsOAuth2Api` (`Qw7YEXqXjNutXTEQ`, `automation@basetis.example`) |
| External services | Google Drive, Google Sheets, n8n Data Table `com.drive.google.identifiers` (`y14Im4Tayi11nMF4`), helper workflow `lib.list-google-drive` (`rhsHAViYSE75HI7i`) |
| Last execution | None recorded |
| Created | 2025-11-13 |
| Last updated | 2026-01-15 |
| Related workflows | [`bonificaciones.upload`](upload.md) — creates the Drive files this workflow would delete |

---

## Trigger

`scheduleTrigger` node named `cron`:

```json
{
  "rule": {
    "interval": [{ "field": "weeks" }]
  }
}
```

No explicit day-of-week or time is set — the default n8n weekly schedule fires once per week (Sunday at midnight server time unless configured otherwise in n8n instance settings). The cron node fires both `bonificaciones-sheet` and `root-dir` fan-out branches in parallel.

---

## High-level flow

```
cron (weekly)
  ├──► bonificaciones-sheet (DataTable: get sheet Drive id)
  │         │
  │         ▼
  │     get-sheet-rows (Google Sheets: read all rows)
  │         │
  │         ▼
  │     sheet-file-ids (Set: extract Drive id from URL column)
  │         │
  │         ▼
  │     sheet-aggregate (Aggregate → sheet_ids[])
  │         │
  │         ▼
  │     merge ◄──────────────────────────────────────────┐
  │         │                                             │
  │         ▼                                             │
  │     filter (Python: drive_ids − sheet_ids)           │
  │         │                                             │
  │         ▼                                             │
  │     split-ids (one item per orphan id)               │
  │         │                                             │
  │         ▼                                             │
  │     delete-file (Drive: permanent delete)            │
  │                                                       │
  └──► root-dir (DataTable: get root folder id)          │
            │                                             │
            ▼                                             │
        list-files (lib.list-google-drive sub-workflow)  │
            │                                             │
            ▼                                             │
        split (SplitOut: one item per Drive file id) ────┘
            │
            ▼
        drive-aggregate (Aggregate → drive_ids[]) ────────►(merge input 1)
```

---

## Step-by-step logic

### 1. Resolve the reference Google Sheet (`bonificaciones-sheet`)
Queries n8n Data Table `com.drive.google.identifiers` (`y14Im4Tayi11nMF4`) for the row where `reference_name = "sheet.bonificaciones.evidencias"`. Returns the row's `identifier` field — the Google Sheets document id that acts as the authoritative list of files that **must not** be deleted.

### 2. Read the authoritative sheet (`get-sheet-rows`)
Google Sheets node (`googleSheetsOAuth2Api`). Reads all rows from Sheet1 (`gid=0`) of the spreadsheet resolved in step 1. Each row is expected to contain a column `Enlace fichero (Drive)` holding a Google Drive share URL.

### 3. Extract Drive file ids from sheet URLs (`sheet-file-ids`)
Set node. For each row, parses `$json['Enlace fichero (Drive)'].split('/').at(-2)` — the second-to-last path segment of a Drive URL, which is the file id. Produces one item per row with field `id`.

### 4. Aggregate sheet ids (`sheet-aggregate`)
Aggregate node. Collapses all items into a single array `sheet_ids: string[]`.

### 5. Resolve the Drive root folder (`root-dir`) [parallel branch]
Queries the same Data Table for `reference_name = "dir.bonificaciones.evidencias"`. Returns the `identifier` of the Google Drive root folder to scan.

### 6. List all Drive files in root folder (`list-files`)
Calls sub-workflow `lib.list-google-drive` (`rhsHAViYSE75HI7i`, display name "Producción — lib.list-google-drive") with:
```json
{ "id": "{{ $json.identifier }}" }
```
Mode `each`, waits for the sub-workflow. The helper recursively (or shallowly — its internals are not examined here) lists files under the given folder and returns one item per file with at least an `id` field.

### 7. Split and aggregate Drive ids (`split` → `drive-aggregate`)
`split` node uses `splitOut` on field `id`, producing one item per Drive file. `drive-aggregate` collapses them to a single array `drive_ids: string[]`.

### 8. Merge both id sets (`merge`)
Merge node in `combineByPosition` mode: input 0 carries `{ sheet_ids[] }` from step 4; input 1 carries `{ drive_ids[] }` from step 7. The merged item carries both arrays.

### 9. Compute orphan ids (`filter`)
Python Code node:
```python
sheet_ids = _input.first().json.sheet_ids
drive_ids  = _input.first().json.drive_ids
for sheet_id in sheet_ids:
    if sheet_id in drive_ids:
        drive_ids.remove(sheet_id)
return {"json": {"ids": drive_ids}}
```
Computes `drive_ids − sheet_ids`: files that exist in the Drive folder but are **not** referenced in the spreadsheet. These are treated as orphans eligible for deletion.

### 10. Split orphan ids (`split-ids`)
`splitOut` on field `ids`, renamed to `id`. Produces one item per orphan Drive file id.

### 11. Permanently delete each orphan (`delete-file`)
Google Drive node, `deleteFile` operation, `deletePermanently: true`. Calls the Drive API to permanently remove the file — **this bypasses Trash**. There is no confirmation step, dry-run mode, or rollback.

---

## Output

No structured output. The workflow terminates after the final `delete-file` node emits Drive API responses (one per deleted file). No caller reads this output — it is a standalone maintenance job.

---

## External services

| Service | Node | What it does |
|---|---|---|
| n8n Data Table `com.drive.google.identifiers` (`y14Im4Tayi11nMF4`) | `bonificaciones-sheet`, `root-dir` | Key-value store mapping `reference_name` strings to Google resource ids. Avoids hard-coding Drive ids in workflow parameters. |
| Google Sheets (`googleSheetsOAuth2Api`) | `get-sheet-rows` | Reads the authoritative spreadsheet — the "keep" list of Drive file URLs. |
| `lib.list-google-drive` (`rhsHAViYSE75HI7i`) | `list-files` | Helper sub-workflow that enumerates files under a given Drive folder id. Returns items with at minimum an `id` field per file. Its recursive depth and pagination behaviour are opaque to this workflow. |
| Google Drive (`googleDriveOAuth2Api`) | `delete-file` | Permanently deletes each file not present in the sheet. No trash step. |

---

## Notes & gotchas

### Why is this inactive?
Unknown. The workflow has **zero execution history** — it was never run in production. It was created 2025-11-13 and last edited 2026-01-15 but never activated. Possible reasons (speculative, in order of likelihood):

1. The authoritative spreadsheet (`sheet.bonificaciones.evidencias`) or root folder (`dir.bonificaciones.evidencias`) were never populated in the Data Table, so the workflow would immediately error or silently delete everything.
2. The deletion logic was judged too risky before the sheet-based "keep" list was validated against actual Drive contents.
3. The workflow was designed as a one-shot cleanup aid, not a recurring job, and was never intended to be activated.

**Before re-enabling:** verify that `com.drive.google.identifiers` has rows for both `sheet.bonificaciones.evidencias` and `dir.bonificaciones.evidencias`, and manually run the sheet → Drive diff in read-only mode to confirm the orphan list is correct.

### Deletion is permanent and irreversible
`deletePermanently: true` bypasses Google Drive Trash. Files deleted by this workflow cannot be recovered from Trash. There is no dry-run branch, no confirmation node, and no logging of deleted ids to a Data Table or Sheets row before deletion.

### Deletion criterion: sheet-orphan, not age-based or verdict-based
Files are deleted solely because they exist in the Drive folder but lack a matching id in the reference spreadsheet. There is no age filter, no KO/OK verdict filter, and no filename-pattern filter. Any file in the scanned root folder that is absent from the sheet is deleted — including files that `bonificaciones.upload` has recently written if the sheet is not up to date.

### `lib.list-google-drive` scope is the full root folder
The `root-dir` Data Table entry resolves to `dir.bonificaciones.evidencias` — likely the same root `<DRIVE_EVIDENCE_ROOT>` used by [`bonificaciones.upload`](upload.md). If the helper lists files recursively across all year/month/employee subfolders, **any** file not in the sheet would be a deletion candidate — including freshly uploaded OK evidence.

### `merge` uses `combineByPosition`
Both inputs must produce exactly one item (the aggregate arrays). If either `sheet-aggregate` or `drive-aggregate` produces zero items (empty sheet or empty folder), `combineByPosition` will still yield one item with one side being null/missing, potentially causing the Python `filter` node to crash or misbehave.

### Drive URL parsing assumes a specific URL format
`$json['Enlace fichero (Drive)'].split('/').at(-2)` works for URLs like `https://drive.google.com/file/d/<id>/view`. A URL with a trailing slash, a query parameter, or a different Drive URL shape (e.g. `https://docs.google.com/...`) would extract the wrong segment silently.

### No sticky notes
The workflow contains no sticky notes documenting intent or usage instructions.

---

## Sticky-note layout

None. The workflow has no sticky notes.
