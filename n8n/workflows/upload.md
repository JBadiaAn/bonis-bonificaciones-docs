# `bonificaciones.upload(filename, data, path)`

Idempotent file write to Google Drive: resolves a slash-separated path to a leaf folder id, searches the root folder for a file with the same name, then either creates a new file or updates the existing one in-place. Used by [`bonificaciones.run`](run.md) to archive each processed timesheet attachment.

| Field | Value |
|---|---|
| Workflow id | `ii0EGyOZVrJF4Z73` |
| n8n instance | flows1.basetis.com |
| Active | yes |
| Node count | 8 (no sticky notes) |
| Trigger | `executeWorkflowTrigger` (`inputSource: passthrough`) |
| Credentials | `googleDriveOAuth2Api` |
| External services | Google Drive, helper workflow `lib.resolve-path-google-drive` (`55Xpc6YXlU5I0699`) |
| Root folder id | `<DRIVE_EVIDENCE_ROOT>` (hard-coded in two places — see Gotchas) |
| Called by | [`bonificaciones.run`](run.md) (`fjdl00exMzxV0olZ`) |
| Calls | `Producción — lib.resolve-path-google-drive` (`55Xpc6YXlU5I0699`) |

---

## Inputs

The trigger uses `inputSource: "passthrough"` — no declared schema. `bonificaciones.run` passes:

| Field | Type | Notes |
|---|---|---|
| `filename` | string | Full encoded filename including verdict, e.g. `2026-05--Joan Badia--KO--12345` or `2026-05-01--Joan Badia--B-FIN-034--OK--12345` |
| `data` | string | base64-encoded binary contents of the file |
| `path` | string | Sub-path relative to the root folder, slash-separated, e.g. `2026/05/Joan Badia` |

For the exact filename construction see [run.md § Step 10](run.md).

---

## High-level flow

```
exec
  │
  ▼
common.resolve-path  (sub-workflow: path + root id → leaf folder id)
  │
  ▼
search file  (Drive getAll: queryString=filename, filter=ROOT folder id, limit=1)
  │
  ▼
set-upload-data  (lift exec.data → top-level "data" field)
  │
  ▼
base64 decode  (convertToFile: data string → binary item)
  │
  ▼
Switch
  ├─ "upload" (output 0): search file result is empty  ──► upload (Drive create, folderId = resolved leaf)
  └─ "update" (output 1): search file result not empty ──► update (Drive update, fileId = existing id)
```

No merge node after the Switch. The workflow terminates on whichever branch fires.

---

## Step-by-step logic

### 1. Resolve target folder (`common.resolve-path`)

Calls sub-workflow `55Xpc6YXlU5I0699` (`Producción — lib.resolve-path-google-drive`) via `executeWorkflow`, mode `each`, `waitForSubWorkflow: true`.

Inputs passed:
```
{
  "path": "{{ exec.path }}",
  "id":   "<DRIVE_EVIDENCE_ROOT>"
}
```

The helper walks the slash-separated `path` segment by segment under the given root id, creating Google Drive sub-folders on the fly if they do not exist. Returns an item whose `json.id` is the Drive id of the deepest (leaf) folder.

### 2. Search for an existing file (`search file`)

Google Drive node, resource `fileFolder`, operation `getAll`:

| Parameter | Value |
|---|---|
| `queryString` | `{{ exec.filename }}` — the raw filename string |
| `filter.folderId` | `<DRIVE_EVIDENCE_ROOT>` (hard-coded root folder id) |
| `filter.whatToSearch` | `files` |
| `limit` | `1` |
| `options.fields` | `id`, `webViewLink`, `name` |

**Important:** the search scope is the **root folder**, not the resolved leaf folder returned by step 1. The resolved id from `common.resolve-path` is used only by the `upload` (create) branch. See Gotchas.

If the Drive API returns no matches, the output item's `json` is an empty object `{}`.

### 3. Lift data field (`set-upload-data`)

A Set node with a single assignment:
```
data = {{ $('exec').item.json.data }}
```

This re-exposes the base64 string as a top-level `data` field on the current item so that the downstream `base64 decode` node can reference it by `sourceProperty: "data"`.

### 4. Decode binary (`base64 decode`)

`convertToFile` node, `operation: toBinary`, `sourceProperty: "data"`. Produces an in-memory binary item ready for upload.

### 5. Branch on file existence (`Switch`)

Two named outputs, strict object-empty check on `$('search file').item.json`:

| Output | Label | Condition | Next node |
|---|---|---|---|
| 0 | `upload` | `$('search file').item.json` is empty | `upload` |
| 1 | `update` | `$('search file').item.json` is not empty | `update` |

No fallback output configured.

### 6a. Create new file (`upload`)

Google Drive node (no explicit `operation` set — n8n default = file upload / create):

| Parameter | Value |
|---|---|
| `name` | `{{ $('exec').item.json.filename }}` |
| `driveId` | `My Drive` (list mode) |
| `folderId` | `{{ $("common.resolve-path").item.json.id }}` — the resolved leaf folder id |

Returns Drive metadata including `id`, `webViewLink`, and `originalFilename`.

### 6b. Update existing file (`update`)

Google Drive node, `operation: update`:

| Parameter | Value |
|---|---|
| `fileId` | `{{ $('search file').item.json.id }}` — id of the match found in step 2 |
| `changeFileContent` | `true` |
| `newUpdatedFileName` | `{{ $('search file').item.json.name }}` — keeps the **existing** filename (not `exec.filename`) |
| `options.trashed` | `false` (un-trashes the file if it was trashed) |
| `options.fields` | `id`, `webViewLink` |

Returns Drive metadata. Note: `originalFilename` is **not** in the requested fields for this branch.

---

## Output

`bonificaciones.run` reads `webViewLink` and `originalFilename` from the result. The exact fields returned depend on which branch fired:

```jsonc
// upload (create) branch
{
  "id":               "<drive file id>",
  "webViewLink":      "https://drive.google.com/file/d/.../view",
  "originalFilename": "<filename echoed back by Drive on creation>"
  // ...other Drive fields n8n includes by default
}

// update branch
{
  "id":          "<drive file id>",
  "webViewLink": "https://drive.google.com/file/d/.../view"
  // originalFilename NOT requested — may be absent
}
```

`bonificaciones.run` stores `webViewLink` into the `bonificaciones.tmp` data table column `drive_url` and `originalFilename` into `filename`.

---

## External services

| Service | Node | Operation | Credential |
|---|---|---|---|
| Google Drive | `search file` | `fileFolder.getAll` (list / search) | `googleDriveOAuth2Api` |
| Google Drive | `upload` | `file` (create, default op) | `googleDriveOAuth2Api` |
| Google Drive | `update` | `file.update` | `googleDriveOAuth2Api` |
| Helper workflow | `common.resolve-path` | `executeWorkflow` → `55Xpc6YXlU5I0699` | none (sub-workflow) |

---

## Notes & gotchas

### Root folder id is hard-coded in two places

`<DRIVE_EVIDENCE_ROOT>` appears in:
1. `common.resolve-path` workflowInputs as the seed `id` — passed to the path-resolution helper so it knows where to start walking.
2. `search file` filter as `folderId` — the search scope.

Both must point to the same root. If the Drive root folder is ever migrated, both places need updating.

### Search scope is the ROOT folder, not the resolved leaf folder

This is the most significant anomaly in the workflow. `search file` searches within the root folder (`<DRIVE_EVIDENCE_ROOT>`), not the resolved `<year>/<month>/<employee>` sub-folder. In Google Drive, `files.list` with a `parents` filter searches only direct children unless `includeItemsFromAllDrives` is used and the query is recursive — however the n8n Google Drive node's `folderId` filter uses the Drive API `'<id>' in parents` query, which is **not recursive by default**. This means:

- If employees' files are stored at the leaf folder level (not directly under root), the search may return no results even for an existing file, causing every run to create a new file instead of updating the previous one. Idempotency may be broken in practice unless the n8n Drive node adds `includeItemsFromAllDrives: true` and `supportsAllDrives: true` — verify against actual Drive API behavior.

### Filename search is a substring / Drive full-text match, not exact-name match

`queryString` passes the raw filename string. Drive's `files.list` `q` parameter interprets this as a full-text search across file metadata (title, description, etc.), not as `name = '<exact>'`. A filename like `2026-05--Joan Badia--KO--12345` could match a file containing that string in its title or other metadata. Using `name = '...'` quoting in the query would make the match exact. As-is, two attachments with overlapping name fragments could match the wrong existing file, though the `--OK--<id>` / `--KO--<id>` suffix makes accidental collisions unlikely.

### Idempotency contract

Same `filename` input → the search finds the existing file → `update` branch fires, content is overwritten in-place, Drive id and sharing link are preserved.

Different `filename` input (e.g. verdict changed from KO to OK between runs, so the encoded name changes) → the search finds nothing → `upload` branch fires, a new file is created. The old file is not deleted. This is intentional: Drive retains the audit trail of both outcomes.

### `update` branch keeps the existing filename, not `exec.filename`

`newUpdatedFileName` is set to `$('search file').item.json.name` (the name already on the Drive file), not to `exec.filename`. This means if `bonificaciones.run` passes a slightly different `filename` that still matches the search (due to the substring-match behavior above), the Drive file retains its original name rather than being renamed. In the normal case (search finds only an exact match) this is a no-op.

### `originalFilename` absent on the update path

The `update` node's `options.fields` only requests `id` and `webViewLink`. `originalFilename` is not listed. `bonificaciones.run`'s `update` step writes `upload file.originalFilename` to the data table `filename` column — this field will be `undefined` / missing when the update branch fires. The data table row's `filename` column may be blank or carry the previously stored value on re-runs.

### Switch has no fallback output

If `$('search file').item.json` is neither empty nor not-empty (e.g. a Drive API error returns a non-object), the Switch silently drops the item. Consider wiring a fallback / error output.

### `set-upload-data` is a passthrough for `data`

The node reads `exec.data` and re-assigns it as `data` on the current item. It exists because `search file` runs after `common.resolve-path` and the active item at that point is the `search file` result — the original `exec` payload is still accessible via the named-node reference `$('exec')`. The decode step needs `data` as a top-level field for `sourceProperty`. Could be inlined into `base64 decode` directly but is kept separate for readability.

---

## Sticky-note layout

No sticky notes. All 8 nodes are ungrouped in the canvas.
