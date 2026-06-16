# `bonificaciones.analyze(user, attachment)`

Validates whether a single Odoo timesheet attachment shows visible evidence of work by a specific employee on one of their assigned projects, during a specific date range. Called by [`bonificaciones.run`](run.md) to decide whether each attachment is acceptable as Bonificaciones SS proof. Gemini 2.5 Pro performs OCR and project matching; code nodes post-process the AI output with strict rules.

| Field | Value |
|---|---|
| Workflow id | `b9UyZmqp9XPfFvPD` |
| n8n instance | `flows1.basetis.com` |
| Active | yes |
| Node count | 23 (16 logic nodes + 7 sticky notes) |
| Trigger | `executeWorkflowTrigger` |
| Credentials | `googlePalmApi` (Google Gemini, bound to both `Google Gemini Chat Model` and `Analyze document1`) |
| Callers | [`bonificaciones.run`](run.md) (`fjdl00exMzxV0olZ`) |
| Callees | none |
| External services | Google Gemini `models/gemini-2.5-pro` |

---

## Inputs

Declared in the `exec` trigger node under `workflowInputs.values`:

| Field | Type | Description |
|---|---|---|
| `user` | object | Full user context from `run`. Must include `work_email`, `display_name`, `from` (ISO date), `to` (ISO date), and `accounts: [{ code, name, … }]` |
| `attachment` | object | Odoo `ir.attachment` row. Must include `name`, `mimetype`, `datas` (base64 binary). |

---

## High-level flow

```
exec
  └─► out-data (lift attachment.datas → top-level "data")
        └─► base64 -d (convertToFile → binary)
                └─► is zip (IF: mimeType contains "zip" OR "rar")
                        │
              ┌─────────┴──────────────────────────────────────────────┐
          TRUE (archive)                                        FALSE (single file)
              │                                                         │
              ▼                                                         ▼
        Compression                                              AI Agent (LangChain)
        (decompress)                                           model: gemini-2.5-pro
              │                                                   system + user prompt
              ▼                                                         │
    Code in JavaScript2                                                 ▼
    (filter to pdf/png/jpeg/                                  Code in JavaScript1
     jpg/webp; one item per file;                            (strip markdown fence,
     set binary_var_name)                                    parse JSON, score projects,
              │                                              select best → flatten)
              ▼                                                         │
    Loop Over Items                                                     ▼
    (splitInBatches)                                             check+set
         │       │                                          (cross-reference accounts,
         │       └─► Analyze document1 (Gemini 2.5 Pro,     infer implied fields,
         │           raw googleGemini node, per-file)        build ko_reason,
         │           binaryPropertyName = binary_var_name    compute status/missing)
         │                   │                                         │
         │         (back into Loop Over Items)                         ▼
         ▼                                                            end
    Code in JavaScript
    (merge per-file results:
     any "visible" wins;
     inference; ko_reason;
     files_processed)
              │
              ▼
            end1
```

The `is zip` node is the **only** branch point. Both paths produce the same top-level output shape but differ in `missing` semantics and optional fields (see Output Shape).

---

## Step-by-step logic

### 1. Decode attachment

| Node | Type | Action |
|---|---|---|
| `out-data` | Set | Assign `$json.attachment.datas` → top-level `data` |
| `base64 -d` | convertToFile | Decode `data` to binary; `fileName = $('exec').item.json.attachment.name`; `mimeType = $('exec').item.json.attachment.mimetype` |

### 2. Type fork — `is zip`

Conditions (OR, case-sensitive):
- `$binary.data.mimeType` contains `"zip"`
- `$binary.data.mimeType` contains `"rar"`

Note: the check is on the **decoded binary's** mimeType, not `attachment.mimetype`. n8n's `convertToFile` may re-sniff the type, so a `.rar` uploaded with `application/octet-stream` is still routed correctly.

---

### 3a. Archive branch (TRUE — zip / rar)

**`Compression`** (n8n compression node, default settings) — decompresses the archive. Emits one item per archived file, each with its own binary key.

**`Code in JavaScript2`** — explodes and filters:
- Iterates all binary keys on the item.
- Keeps only files whose `fileName` extension or `mimeType` suffix is one of: `pdf`, `png`, `jpeg`, `jpg`, `webp`. All others are silently dropped.
- For each kept file: creates a new item with `json.binary_var_name = <key>` and `binary = { [key]: … }`.
- Items with no valid binary data are removed (`return []`).

**`Loop Over Items`** (splitInBatches) — drives the per-file loop. Output index 0 (done) → `Code in JavaScript`. Output index 1 (batch) → `Analyze document1`.

**`Analyze document1`** (raw `@n8n/n8n-nodes-langchain.googleGemini`, `resource: document`) — sends each file to Gemini 2.5 Pro:
- `inputType: binary`
- `binaryPropertyName = {{ $('Code in JavaScript2').item.json.binary_var_name }}`
- Returns its response in `$json.content.parts[0].text`
- Status enum for this prompt: **only `visible` | `not_found`** (no `implied`). See Prompts section.

**`Code in JavaScript`** (after loop completes) — merges all per-file results:
- Reads `$('exec').item.json.user` for expected values.
- Parses each item's `content.parts[0].text` (strips markdown fences).
- For each field `email | name | date | project_name | project_ca`: takes the first response marked `visible`, otherwise `not_found`.
- **Inference** (same as single-file branch):
  - `name visible & email not_found` → `email = { value: expected.email, status: "implied" }`
  - `email visible & name not_found` → `name = { value: expected.name, status: "implied" }`
  - `project_name visible & project_ca not_found` → `project_ca = { value: expected.project_ca, status: "implied" }`
  - `project_ca visible & project_name not_found` → `project_name = { value: expected.project_name, status: "implied" }`
- `ko_reason` is built from:
  - `"correu o nom del treballador"` if both email and name are `not_found`
  - `"CA o nom del projecte"` if both project_ca and project_name are `not_found`
  - `"data"` if date is `not_found`
  - Full string: `"No s'ha trobat: " + reasons.join(", ")`, or `"no ko"` if no reasons.
- `status = reasons.length === 0`
- **`missing`** (archive branch — looser): `true` if `name`, `project_name`, or `project_ca` is `"implied"`. Fields at `not_found` that triggered a ko_reason do NOT set `missing` here — they set `status = false`.
- `files_processed = parsed.length`

Emits to `end1`.

---

### 3b. Single-file branch (FALSE — not zip / rar)

**`AI Agent`** (LangChain `@n8n/n8n-nodes-langchain.agent`, `promptType: define`, `hasOutputParser: true`):
- Model: `Google Gemini Chat Model` → `models/gemini-2.5-pro` (wired via `ai_languageModel` connection)
- System prompt: strict OCR + extraction rules (see Prompts section)
- User prompt: interpolated with `work_email`, `display_name`, `from`, `to`, and `accounts.map(a => name [CA: code]).join(', ')`
- Status enum: `visible | implied | not_found` for all fields except `date` (only `visible | not_found`)
- Output: `$json.output` or `$json.text` (LangChain agent output field). `hasOutputParser: true` is set but **no structured output parser node is wired** — output is raw text, may contain markdown fences.
- **Note on `date`**: the single-file AI Agent prompt uses `"value_found"` for the date field (the actual date found formatted as DD/MM/YYYY), not `"value"` as the archive prompt does.

**`Code in JavaScript1`** — parses AI Agent output:
- Reads `$input.first().json.output` (falls back to `.text`, then `.content.parts[0].text`).
- Strips markdown fences: `.replace(/```json\n?/g, '').replace(/```/g, '').trim()`
- Parses JSON; iterates `parsed.projects[]`.
- Scores each project: `getScore(name_status) + getScore(ca_status)` where `visible=2`, `implied=1`, `not_found=0`.
- Selects highest-scoring project as `bestProject`.
- Returns flat object:
  ```js
  {
    email: parsed.email,
    name: parsed.name,
    date: parsed.date,             // { value_found: "DD/MM/YYYY", status: "visible|not_found" }
    project_name: { value: bestProject.project_name, status: bestProject.name_status },
    project_ca:   { value: bestProject.project_ca,   status: bestProject.ca_status },
    evidence: bestProject.evidence_found,
    location_justification: bestProject.project_name_ca
  }
  ```

**`check+set`** (Code node — the most important node in this branch) — cross-references with `userData = $('exec').first().json.user`:
- `matchingAccount = userData.accounts.find(acc => acc.name === item.project_name.value || acc.code === item.project_ca.value)`
- `expected = { email: work_email, name: display_name, date: from, project_name: matchingAccount?.name, project_ca: matchingAccount?.code }`
- **Inference** (same four rules as archive branch, but only infers project fields when `matchingAccount` exists)
- **Validation** (builds `reasons[]`):
  - `"correu o nom del treballador"` if both email and name are `not_found`
  - `"CA o nom del projecte"` if `!matchingAccount` OR both project_ca and project_name are `not_found`
  - `"data"` if `date.status === "not_found"`
- `ko_reason = reasons.length > 0 ? "No s'ha trobat: " + reasons.join(", ") : "no ko"`
- `status = reasons.length === 0`
- **`missing`** (single-file branch — stricter): `true` if ANY of the following:
  - `email.status === "not_found"`
  - `name.status === "not_found"`
  - `project_name.status !== "visible"`
  - `project_ca.status !== "visible"`
  - `date.status !== "visible"`

Emits to `end`.

---

## Output shape

Both branches converge (single-file on `end`, archive on `end1`). The emitted JSON:

```jsonc
{
  // — always present —
  "email":        { "value": "...", "status": "visible|implied|not_found" },
  "name":         { "value": "...", "status": "visible|implied|not_found" },
  "date":         { "value_found": "DD/MM/YYYY", "status": "visible|not_found" },
  //              ^ single-file branch uses "value_found"; archive branch uses "value" (the expected date, not actual found)
  "project_name": { "value": "...", "status": "visible|implied|not_found" },
  "project_ca":   { "value": "B-XXX-...", "status": "visible|implied|not_found" },
  "ko_reason":    "no ko" | "No s'ha trobat: correu o nom del treballador[, CA o nom del projecte][, data]",
  "status":       true | false,
  "missing":      true | false,

  // — single-file branch only —
  "evidence":               "raw quote from the image",
  "location_justification": "where the data was found",

  // — archive branch only —
  "files_processed": <number>
}
```

**Contract with `bonificaciones.run`:** `run` reads `status`, `missing`, `ko_reason`, `date.value_found` (or `date.value` — see note), `name.value`, and `project_ca.value`. It also uses `user.accounts.find(a => a.code === project_ca.value).name` to look up the project name for the Drive filename and overlay text.

---

## Prompts

### Single file — `AI Agent` system message (verbatim)

```
You are a High-Precision OCR and Data Extraction Agent. Your task is to perform a literal, character-for-character audit of technical screenshots to verify user identity and project data.

### MANDATORY SCANNING RULES:

1. ZERO-GAP SEARCH (NON-LINEAR): 
   - DO NOT follow a specific reading order. Treat the entire image as a collection of strings. 
   - Data (CA Code, Name, Project, Email) can appear ANYWHERE: in the very first pixels, buried in git logs, inside bracketed metadata [ ], within terminal paths, or as part of a commit message.
   - Do not ignore text just because it looks like a header, a footer, or a technical "hash". 

2. STRICT NAME MATCHING (NO INITIALS): 
   - To mark a Name as "visible", the full first name must be present (e.g., "alex olle", "alex.olle", "alexolle", "empleat3@basetis.example"). 
   - DO NOT accept first-letter initials as a full match. If you only find an initial-based username like "a.olle", mark the name status as "implied", NOT "visible".

3. STRICT CA CODE MATCHING (TOTAL IMAGE AUDIT):
   - To mark a CA Code as "visible", the exact alphanumeric code (e.g., CA-1234, B-FIN-034-001) must appear explicitly anywhere in the image. 
   - Check inside square brackets, parentheses, and prefixes. Do not guess or infer. If it is not explicitly written, mark the CA status as "not_found" or "implied" (if context suggests it strongly but the number is missing).

4. PROJECT NAME MATCHING (GLOBAL SCAN): 
   - Look EVERYWHERE in the screenshot for the project name or CA code. 
   - Check GIT COMMITS specifically (commit messages, git log, git status, branch names).
   - Check code comments, breadcrumb paths, folder structures (e.g., /firabarcelona/donationroom/), repository names, open tab names, and terminal outputs.
   - The visibility may be implied if the project name is partially visible or its just the project acronym and in your own criteria needs to be specified later with image edition

5. DATE RANGE MATCHING (FORMAT FLEXIBILITY):
   - If ANY date visible in the screenshot (DD/MM/YYYY, "Dec 30 2025", etc.) falls WITHIN the provided target date range, mark the date status as "visible".

6. STATUS DEFINITIONS:
   - "visible": The exact text/full name/exact CA code is found literally anywhere.
   - "implied": Partial match, initials (e.g., "a.olle"), or project confirmed via path/context without the literal target string.
   - "not_found": No recognizable link exists at all.

### OUTPUT REQUIREMENT:
Return ONLY a valid JSON object. No preamble, no markdown blocks. Evaluate the Project Name and the Project CA code SEPARATELY.

{
  "email": { 
    "value": "{{ $('exec').item.json.user.work_email }}", 
    "status": "visible|implied|not_found" 
  },
  "name": { 
    "value": "{{ $('exec').item.json.user.display_name }}", 
    "status": "visible|implied|not_found" 
  },
 "date": { 
    "value_found": "The actual most relevant date you found in the image, strictly formatted as DD/MM/YYYY.", 
    "status": "visible|not_found" 
  },
  "projects": [
    {
      "project_name": "Name from input",
      "name_status": "visible|implied|not_found",
      "project_ca": "Only the CA Code from input (e.g., B-LSC-002-002)",
      "ca_status": "visible|implied|not_found",
      "evidence_found": "Quote the specific line(s) containing the data points",
      "project_name_ca": "Justification of WHERE it was found (e.g. 'Line 1 brackets' or 'Git commit message')"
    }
  ]
}
```

### Single file — `AI Agent` user message (verbatim, interpolated at runtime)

```
Analyze the attached technical screenshot to verify the user identity and project data based on your system rules. 
### TARGET DATA TO FIND:
- Email: {{ $('exec').item.json.user.work_email }}
- Name: {{ $('exec').item.json.user.display_name }}
- Date Range: {{ $('exec').item.json.user.from }} to {{ $('exec').item.json.user.to }}
- Projects to Detect: {{ $('exec').item.json.user.accounts.map(a => `${a.name} [CA: ${a.code}]`).join(', ') }}
```

### Multi-file (archive) — `Analyze document1` prompt (verbatim, single combined prompt field)

```
You are a high-precision OCR and Data Extraction Agent. Analyze the technical document (screenshot of Git GUI, terminal, or IDE) to verify the identity and project data.

### TARGET DATA TO FIND:
- email: {{ $('exec').item.json.user.work_email }}
- name: {{ $('exec').item.json.user.display_name }}
- date: {{ $('exec').item.json.user.from }}
- project_name: {{ $('exec').item.json.user.accounts[0].name }}
- project_ca: {{ $('exec').item.json.user.accounts[0].code }}

### MANDATORY RIGOROUS MAPPING RULES:
1. CODE COMMENT SCAN (CRITICAL): Search the top sections of any open file for header comments (e.g., "PROYECTO:", "PROJECT:", "CA:"). If the project name or CA matches these lines, mark as "visible".
2. DUAL-KEY PROJECT SEARCH: Scan for BOTH the 'project_name' and the 'project_ca' independently. Check window titles, sidebar folder structures, breadcrumbs, and branch names (e.g., /feature/CA-CODE-123). If either is found, mark as "visible".
3. FOOTER & PATH INSPECTION: Deconstruct every file path (e.g., /firabarcelona/project-slug/). You MUST analyze individual path segments. If a segment matches the project slug or CA code, it is a positive match.
4. USER IDENTITY ALIASES: Mark name and email as "visible" if you find the full string OR technical variations (e.g., "firstname.lastname", "username", or "First Last") appearing in Author columns or headers.
5. FLEXIBLE DATE LOGIC: Dates can appear in any format (ISO, "DD-MM-YYYY", etc.). Mark as "visible" if any timestamp matches the Month and Year of the expected date.
6. STATUS DEFINITIONS:
   - "visible": Exact text, CA code, or clear technical match found.
   - "not_found": No recognizable link exists.

### OUTPUT REQUIREMENT:
Return ONLY a valid JSON object. No markdown code blocks (```) or preamble.

{
  "email": { "value": "{{ $('exec').item.json.user.work_email }}", "status": "visible|not_found" },
  "name": { "value": "{{ $('exec').item.json.user.display_name }}", "status": "visible|not_found" },
  "date": { "value": "{{ $('exec').item.json.user.from }}", "status": "visible|not_found" },
  "project_name": { 
    "value": "{{ $('exec').item.json.user.accounts[0].name }}", 
    "status": "visible|not_found",
    "evidence": "Quote the exact text or path segment found" 
  },
  "project_ca": { 
    "value": "{{ $('exec').item.json.user.accounts[0].code }}", 
    "status": "visible|not_found",
    "evidence": "Quote the exact code or branch name found"
  }
}
```

**Key differences between the two prompts:**
- Archive prompt has no `"implied"` status — only `visible | not_found`. Inference happens in `Code in JavaScript` post-merge.
- Archive prompt targets only `accounts[0]` (first account), not the full account list. All per-file results are merged before multi-account matching.
- Archive prompt uses `"value"` for `date` (the expected date string), not `"value_found"`.
- Single-file prompt uses `"value_found"` for `date` (actual date found in the image formatted DD/MM/YYYY).
- Single-file prompt uses a `projects: []` array (one entry per candidate project); archive prompt uses flat `project_name` / `project_ca` fields.
- Single-file prompt includes `evidence_found` and `project_name_ca` justification fields; archive prompt uses `evidence` per field.

---

## `missing` vs `status` semantics

| `status` | `missing` | Meaning | `run` behavior |
|---|---|---|---|
| `true` | `false` | All fields visible, no ko. | Upload original, mark OK. |
| `true` | `true` | Analysis passed but some fields were implied/not visible. | Run `edit` to overlay inferred info, upload edited, mark OK. |
| `false` | `true` | Some fields were inferred but overall verdict is KO. | Run `edit` (overlay diagnostic text), upload, mark KO. |
| `false` | `false` | Clean KO — nothing implied, all missing fields are failures. | Run `edit`, upload, mark KO. |

**Catalan `ko_reason` fragments (in order):**
1. `"correu o nom del treballador"` — neither email nor name found
2. `"CA o nom del projecte"` — project not matched in accounts list OR both project fields not_found
3. `"data"` — no date found in range

Full string: `"No s'ha trobat: <fragment1>[, <fragment2>][, <fragment3>]"`, or `"no ko"` if none.

**`missing` calculation differs by branch:**
- **Single-file** (stricter): any of `email not_found`, `name not_found`, `project_name !== visible`, `project_ca !== visible`, `date !== visible` → `missing = true`
- **Archive**: only `name`, `project_name`, or `project_ca` at `"implied"` → `missing = true`. A `not_found` that triggered `status = false` does not additionally set `missing`.

---

## External services

| Service | Node | Model / endpoint |
|---|---|---|
| Google Gemini | `AI Agent` (via `Google Gemini Chat Model` sub-node) | `models/gemini-2.5-pro` |
| Google Gemini | `Analyze document1` (raw `googleGemini` node) | `models/gemini-2.5-pro` |
| Google Gemini | `Analyze document` (orphan node — no incoming wire) | `models/gemini-2.5-pro` |

Credential: `googlePalmApi` (bound to `Google Gemini Chat Model` and `Analyze document1`).

---

## Notes & gotchas

- **Orphan node**: `Analyze document` (node id `6ba081d9-7bc9-4d67-8e7c-8ee7eaef5de2`, position `[784, 208]`) has no incoming wire. Its output connection points to nothing. It is a leftover from an earlier iteration and is never executed. Its prompt is identical in structure to `Analyze document1` but uses the old single-file prompt style. Safe to ignore (or delete in a future cleanup pass).

- **`hasOutputParser: true` with no parser wired**: the `AI Agent` node declares `hasOutputParser: true` but no structured output parser node is connected. The agent's raw text reply (often with markdown fences) is parsed by `Code in JavaScript1` instead. This is intentional — the `.replace(/```json\n?/g, '').replace(/```/g, '')` cleanup handles it.

- **Archive prompt only looks at `accounts[0]`**: `Analyze document1`'s prompt hardcodes `accounts[0].name` / `accounts[0].code`. This means per-file Gemini analysis is anchored to the first account; only in `Code in JavaScript` (after loop merging) is inference applied. For employees with a single CA this is fine; for employees with multiple CAs, files referencing a non-first CA will come back `not_found` from Gemini but may be rescued by the inference step if the first-account fields are visible.

- **Output shape asymmetry**: `evidence`, `location_justification` are present only in single-file output. `files_processed` is present only in archive output. `date.value_found` (actual found date) only in single-file; `date.value` (expected date) only in archive. Callers must handle both.

- **`googlePalmApi` credential scope**: must have access to `models/gemini-2.5-pro`. Both the raw Gemini node and the LangChain chat model use the same credential id.

- **Binary mode `separate`**: workflow setting `binaryMode: "separate"` means binary payloads are stored outside the item JSON. The `base64 -d` node and `Analyze document1` use the binary slot by name (`data` and `binary_var_name` respectively).

- **Typo in archive sticky note**: `Sticky Note4` reads "We exctract the names of the binary data" — misspelling of "extract". Cosmetic only.

---

## Sticky-note layout

| Note | Label | Covers |
|---|---|---|
| `Sticky Note` | "Decode attachment" | `out-data`, `base64 -d` |
| `Sticky Note1` | "Check for compression" | `is zip` |
| `Sticky Note2` | "Decompress if needed" | `Compression` |
| `Sticky Note3` | "Get names and type" | `Code in JavaScript2` |
| `Sticky Note4` | (implementation note) | "This step is needed to itemize the attachments…" |
| `Sticky Note5` | "Analyse each document, then join the info and send" | `Loop Over Items`, `Analyze document1`, `Code in JavaScript`, `end1` |
| `Sticky Note6` | "Analyse the document and send the info" | `AI Agent`, `Code in JavaScript1`, `check+set`, `end` |
