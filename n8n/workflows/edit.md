# `bonificaciones.edit(data, mimetype, text, filename)`

Overlays a text annotation on top of an image, a PDF, or every supported file inside an archive. Called by [`bonificaciones.run`](run.md) to stamp inferred metadata (worker name, date, project code) on attachments that Gemini could not verify literally, so a reviewer can later see what should have been there.

| Field | Value |
|---|---|
| Workflow id | `667L35Duz8IaeV4M` |
| n8n instance | `flows1.basetis.com` |
| Active | yes |
| Node count | 44 (incl. 11 sticky notes) |
| Trigger | `executeWorkflowTrigger` |
| Credentials | `googlePalmApi` (Gemini), `pdfcoApi` (PDFco) |
| Callers | [`bonificaciones.run`](run.md) (`fjdl00exMzxV0olZ`) |
| Callees | none |
| External services | Google Gemini (`models/gemini-3-pro-preview`), PDFco REST API, n8n built-in `editImage` (ImageMagick) |

---

## Inputs

Declared explicitly in the `exec` trigger node (`workflowInputs.values`):

| Field | Type | Notes |
|---|---|---|
| `data` | string | base64-encoded source file (image, PDF, or archive) |
| `mimetype` | string | e.g. `image/png`, `application/pdf`, `application/zip` |
| `text` | string | Text to overlay (any length; the AI/edit nodes wrap it) |
| `filename` | string | Used when re-archiving (Compression1 output name) and as the upload name for PDFco scratch space |

---

## High-level flow

Three top-level branches, selected by `format detector` (5-output switch on `mimetype`):

```
exec
  └─► format detector (switch on mimetype, 5 outputs)
        │
        ├─ output 0: mimetype contains "zip" ─┐
        ├─ output 1: mimetype contains "rar" ─┤──► data1 ──► Compression (decompress) ──► Code in JavaScript
        │                                                              (fan out: one item per allowed inner file)
        │                                                                   │                    │
        │                                                                   ▼                    ▼
        │                                                           Loop Over Items           Aggregate
        │                                                           (output 1 = body)       (collect keys)
        │                                                                   │
        │                                                           format detector1 (3-way)
        │                                                             │           │           │ (fallback)
        │                                                             ▼           ▼           ▼
        │                                                          info1        PDFco6    Loop Over Items
        │                                                          edit1        PDFco7    (skip: no-op)
        │                                                          Loop         PDFco5
        │                                                                    HTTP Req1
        │                                                                       Loop
        │                                                  ──────────────────────────────────────────────
        │                                                  After loop (output 0 of Loop Over Items):
        │                                                    Merge (combineAll: Aggregate × loop output)
        │                                                    Code in JavaScript1 (collapse to single item)
        │                                                    Compression1 (re-zip)
        │                                                    base (extractFromFile → base64)
        │
        ├─ output 2: mimetype startsWith "image"
        │      └─► data ──► info ──► Prepare Image for Analysis ──► AI Agent ──► edit ──► base64
        │
        ├─ output 3: mimetype contains "pdf"
        │      └─► data2 ──► PDFco Api1 ──► PDFco Api4 ──► PDFco Api ──► HTTP Request ──► base65
        │
        └─ output 4 (fallback "extra")
               └─► not image (Stop and Error: "Invalid format")
```

---

## Step-by-step logic

### 1. Top-level format detector

Switch node (`format detector`) with `fallbackOutput: extra`, case-insensitive:

| Output index | Condition | Target node |
|---|---|---|
| 0 | `mimetype` contains `"zip"` | `data1` (archive branch) |
| 1 | `mimetype` contains `"rar"` | `data1` (archive branch) |
| 2 | `mimetype` startsWith `"image"` | `data` (image branch) |
| 3 | `mimetype` contains `"pdf"` | `data2` (PDF branch) |
| 4 (extra) | fallback | `not image` → Stop and Error `"Invalid format"` |

Both zip and rar rules (outputs 0 and 1) wire to the same `data1` node — effectively the same branch.

---

### 2. Image branch (single file)

| Node | Type | Action |
|---|---|---|
| `data` | convertToFile | Decode `exec.data` (base64) → binary, `operation: toBinary`, `sourceProperty: "data"` |
| `info` | editImage | `operation: information` — reads image metadata: `size.width`, `size.height`, `format`, `Channel Statistics` (R/G/B Mean values as strings like `"0.5 (0.5)"`) |
| `Prepare Image for Analysis` | Set | Lifts `$json.size.width` → `imageWidth`, `$json.size.height` → `imageHeight`; passes through all other fields (`includeOtherFields: true`) |
| `AI Agent` | LangChain agent | Calls `Google Gemini Chat Model` (`models/gemini-3-pro-preview`) with vision input. See *Prompts* section below. Returns `$json.output` with `{ positionX, positionY, fontSize, lineLength, reasoning }`. The `Structured Output Parser` is wired via `ai_outputParser`. |
| `edit` | editImage text overlay | Draws `exec.text` on the binary. Position, fontSize, lineLength from `$json.output`. Font: `/usr/share/fonts/truetype/msttcorefonts/Courier_New_Bold.ttf`. Color: auto-computed from `Prepare Image for Analysis` channel statistics — `(meanR + meanG + meanB) / 3 < 0.5 → '#FFFF00'` (yellow), else `'#0000FF'` (blue). Format preserved via `$('Prepare Image for Analysis').item.json.format`. **Note:** `dataPropertyName` is set to the expression `$('info').item.binary.data` — this resolves to the string `"[object Object]"`, so the node falls back to the default `data` binary key. This is a latent bug that happens to work because n8n defaults to `data` when the property name is invalid. |
| `base64` | extractFromFile | `operation: binaryToPropery` — re-encodes edited binary to base64 in `data` |

---

### 3. PDF branch (single file)

PDFco does not accept inline binary — it requires a URL. The workflow uploads to PDFco's scratch space first, then overlays, then re-downloads.

| Node | Type | Action |
|---|---|---|
| `data2` | convertToFile | Decode `exec.data` → binary |
| `PDFco Api1` | PDFco `Upload File to PDF.co` | `binaryData: true`, `name: exec.filename`. Returns `{ url: "<PDFco scratch URL>" }`. TTL 24h (per sticky note). |
| `PDFco Api4` | PDFco `PDF Information & Form Fields` | `url: $json.url` (PDFco Api1 output). Returns page rectangle: `body.PageRectangle.Width`, `body.PageRectangle.Height`. |
| `PDFco Api` | PDFco `Add Text/Images to PDF` | `url: $('PDFco Api1').item.json.url`. Annotation: `text = exec.text`, `x = PageRectangle.Width * 0.1`, `y = PageRectangle.Height * 0.05`, font Courier New bold, size 14, color `#FE0000` (red), `width = PageRectangle.Width * 0.8`. Returns `{ url: "<new PDFco URL>" }`. |
| `HTTP Request` | httpRequest | GET `$json.url` (PDFco Api output), `responseFormat: file`. Downloads modified PDF as binary. |
| `base65` | extractFromFile | `operation: binaryToPropery` — re-encodes to base64. (Note: node is named `base65`, not `base64` — typo in workflow.) |

---

### 4. Archive branch (zip / rar)

#### 4a. Decompress and itemize

| Node | Type | Action |
|---|---|---|
| `data1` | convertToFile | Decode `exec.data` → binary |
| `Compression` | compression | Decompress. Outputs one item with multiple binary keys (one per inner file). |
| `Code in JavaScript` | code | Filters binary keys to allowed extensions/mimes (`pdf`, `png`, `jpeg`, `jpg`, `webp`). Explodes each surviving key into its own item with `binary_var_name = <key>`. Items with no allowed files are dropped entirely. |

`Code in JavaScript` fans out its output to **two** downstream nodes simultaneously:
- `Loop Over Items` (input 0) — iterates per file for editing
- `Aggregate` (input 0) — collects all `binary_var_name` values upfront for re-archiving

#### 4b. Per-file loop body

`Loop Over Items` is a `splitInBatches` node. Its output 1 (batch body) feeds `format detector1`.

`format detector1` (3-output switch, case-insensitive, `fallbackOutput: extra`):

| Output | Condition | Branch |
|---|---|---|
| 0 | `mimetype` startsWith `"image"` | Image inner loop |
| 1 | `mimetype` contains `"pdf"` | PDF inner loop |
| 2 (extra) | fallback | Back to `Loop Over Items` input 0 (skip — no modification) |

**Image inner loop:**

| Node | Action |
|---|---|
| `info1` | `editImage information`, `dataPropertyName: $json.binary_var_name` — reads metadata from the dynamically-named binary slot |
| `edit1` | `editImage text`, `dataPropertyName: $('Loop Over Items').item.json.binary_var_name`. Text: `exec.text`. Position: `x = width * 0.6`, `y = height * 0.05`. Font: Courier New Bold TTF, size 16. Color: auto by channel statistics (same formula as single-image branch, reading from current item's `$json["Channel Statistics"]`). Format from `$json.format`. |
| → `Loop Over Items` input 0 | Feed result back to the batch collector |

**PDF inner loop:**

| Node | Action |
|---|---|
| `PDFco Api6` | Upload binary (`binaryData: true`, `name: exec.filename`). Returns `{ url: "..." }`. |
| `PDFco Api7` | PDF Information — reads `body.PageRectangle.Width/Height` |
| `PDFco Api5` | Add Text/Images: `url: $('PDFco Api6').item.json.url`, same overlay parameters as single-PDF branch (`x = width*0.1`, `y = height*0.05`, red Courier New bold 14, width = `width*0.8`) |
| `HTTP Request1` | GET `$json.url`, `responseFormat: file` |
| → `Loop Over Items` input 0 | Feed result back |

#### 4c. Re-archive

After all batches are done, `Loop Over Items` output 0 (done signal) merges with the pre-collected key list:

| Node | Action |
|---|---|
| `Merge` | `mode: combine`, `combineBy: combineAll` — joins `Aggregate` output (input 0) and `Loop Over Items` done signal (input 1) |
| `Code in JavaScript1` | Collapses all per-item binaries into a single item. First item's JSON is kept as the base. If two items share a binary key name, the later one is renamed `<key>_<index>` to avoid collision. |
| `Compression1` | `operation: compress`, `binaryPropertyName: <all binary_var_name values joined with ", ">`, `fileName: exec.filename`. Re-zips into the original filename. |
| `base` | extractFromFile `binaryToPropery` — re-encodes re-zipped archive to base64 |

---

## Output

In all three branches the workflow terminates at an `extractFromFile` node that emits `data` as a base64 string. The implicit output to the caller is whatever that last node emits:

```jsonc
{
  "data": "<base64-encoded edited file>"
  // plus whatever other fields survived the pipeline (exec fields pass through)
}
```

[`bonificaciones.run`](run.md) reads `data` from this output and forwards it to [`bonificaciones.upload`](upload.md) as the new file content. The filename passed to `upload` is constructed by `run` (not by this workflow).

---

## Prompts

### `AI Agent` — image branch only

This node is triggered only for the **single-file image branch**. The archive image inner loop uses hard-coded coordinates and does not call Gemini.

**System prompt (verbatim):**

```
You are a Vision-AI Typography Engineer. Your goal is to analyze images for "Negative Space" and provide precise coordinates for text overlays by strictly avoiding any visual "Edge Activity" or existing content.

### Placement Rules:
1. Collision Objects: Treat all existing text, logos, human subjects, UI elements, and embedded screenshots as solid obstacles.
2. OCR Awareness: Perform a mental scan for existing text. Maintain a clearance of at least 20px from any detected characters or lines.
3. Safety Margin: Maintain a padding of at least 3% of the total image dimensions from the outer edges.
4. Surface Analysis: Only place text in "Dead Zones"—areas with zero pixel variance (solid colors).

### Bounding Box Math:
- Width = lineLength * fontSize * 0.6
- Height = (Total Characters / lineLength) * fontSize * 1.2

### Validation Logic:
The entire rectangle from (positionX, positionY) to (positionX + Width, positionY + Height) must be completely clear of any background detail, text, or UI elements.

### Zonal Priority:
1. Top 20% (avoiding headers).
2. Far-right sidebar/empty gutter.
3. Bottom-most empty regions.

### Response Format:
Return ONLY a raw JSON object. Do not include markdown formatting, backticks, or introductory text.
```

**User prompt (verbatim, with interpolations shown as `{{ }}):**

```
You are a Vision-AI Typography Engineer and Spatial Analyst. Your goal is to analyze the provided image to identify "Negative Space" and provide precise Top-Left coordinates for a multi-line text overlay.

### INPUT DATA:
- Dimensions: {{ $json.imageWidth }}x{{ $json.imageHeight }}px
- Input Text: "{{ $('format detector').item.json.text }}"

### TASK:
1. OBSTACLE MAPPING: Identify and avoid all "Forbidden Zones," including existing Jira text, descriptions, UI buttons, and embedded evidence images.
2. CLEARANCE VERIFICATION: Identify 3 possible "Dead Zones." A valid zone must have zero pixel variance (solid color) and zero "Edge Activity. And no text even between possible lines treat the bounding box as a whole" After finding these three iterate over the image dividing it in 32 squares and rank them from least to most edge variance and see if you monochrome 3 findings with small to ideally none pixel variance match the ranking of 32 squares, if not correct and repeat.

3. BOUNDING BOX CALCULATION (Multi-line Aware):
   - Assume the text will wrap if you see fit.
   - Calculated Width = (lineLength * fontSize * 0.7)
   - Calculated Height = (Total Characters / lineLength) * fontSize * 1.5 (Buffer for multi-line spacing).
   - The entire calculated rectangle must fit within a single-color grid area with a 10px safety buffer from any obstacle, be thorough.

### PLACEMENT RULES:
- EDGE SAFETY: Maintain a 3% margin from the image borders.
- UNIFORM BACKGROUND: The placement coordinates must ensure the entire bounding box resides on a background of the same color. Perform a grid check to ensure no color transitions or UI lines intersect the box.
- PRIORITIZE THE LARGEST EMPTY SPACE WHERE THE BOUNDING BOX FITS WITH NO EDGE OR BACKGROUND COLOR CHANGES

### OUTPUT REQUIREMENT:
Return ONLY a raw JSON object. Do not include markdown, backticks, or preamble. Provide the single best candidate based on the highest clearance score.

{
  "positionX": [number],
  "positionY": [number],
  "fontSize": [number 15-18],
  "lineLength": [number],
  "reasoning": "Explain specific obstacles avoided (e.g., 'comment box border') and confirm background color uniformity for both lines of text."
}
```

**Structured Output Parser schema:**

```json
{
  "type": "object",
  "properties": {
    "positionX":  { "type": "number", "description": "X coordinate (px) for top-left corner of text" },
    "positionY":  { "type": "number", "description": "Y coordinate (px) for top-left corner of text" },
    "fontSize":   { "type": "number", "description": "Recommended font size (typically 15-18)" },
    "lineLength": { "type": "number", "description": "Max characters per line before wrapping" },
    "reasoning":  { "type": "string", "description": "Why this area was chosen; confirms background uniformity" }
  },
  "required": ["positionX", "positionY", "fontSize", "lineLength", "reasoning"]
}
```

The parser is wired via `ai_outputParser` to the agent. The agent's `hasOutputParser: true` flag is set and the Structured Output Parser is connected — so the output is structured (unlike `bonificaciones.analyze` which parses raw text in code).

---

## External services

### Google Gemini (`googlePalmApi` credential)

- Model: `models/gemini-3-pro-preview`
- Used only in the **single-file image branch** (`Google Gemini Chat Model` → `AI Agent`)
- Not used for PDF or archive branches
- Vision input: the image binary is passed via the LangChain agent's multimodal input

### PDFco (`pdfcoApi` credential)

Used in both the **single-PDF** and **archive-PDF inner** branches. Full call sequence per PDF:

| Step | PDFco operation | Key parameters |
|---|---|---|
| 1. Upload | `Upload File to PDF.co` | `binaryData: true`, `name: exec.filename`. Returns `{ url }`. Scratch file auto-deleted after **24 hours**. |
| 2. Info | `PDF Information & Form Fields` | `url: <upload url>`. Returns `body.PageRectangle.{ Width, Height }`. |
| 3. Overlay | `Add Text/Images to PDF` | `url: <upload url>`, annotation: `text, x=W*0.1, y=H*0.05, size=14, color=#FE0000, fontBold=true, fontName="Courier New", width=W*0.8`. Returns new `{ url }`. |
| 4. Download | HTTP GET | `url: <overlay result url>`, `responseFormat: file`. Downloads binary. |

The Upload URL (step 1) and the Overlay result URL (step 3) are different. Step 3's `url` input is pinned to the step 1 URL (the original upload), not the step 2 info URL.

### n8n `editImage` (ImageMagick)

Used in image branches only. Two operations:
- `information` — reads metadata (size, format, channel statistics)
- `text` — draws text overlay with configurable position, font, size, color

Font path: `/usr/share/fonts/truetype/msttcorefonts/Courier_New_Bold.ttf` — must be installed on the n8n Docker container.

### n8n `compression`

Two uses:
- `Compression` (decompress, no operation set — defaults to decompress). Input: single binary item. Output: one item with one binary key per inner file.
- `Compression1` (operation: `compress`). Input: single item with multiple binary keys. Output: one zipped binary.

---

## Rendering parameters

| Branch | Font | Size | Color | Position |
|---|---|---|---|---|
| Single image | Courier New Bold TTF | AI-decided (15–18) | Auto: yellow (`#FFFF00`) on dark images, blue (`#0000FF`) on light | AI-decided |
| Archived image | Courier New Bold TTF | 16 | Auto: yellow/blue by per-image channel stats | Hard-coded: `x = width*0.6`, `y = height*0.05` |
| Single PDF | Courier New (bold) | 14 | Red `#FE0000` | `x = pageWidth*0.1`, `y = pageHeight*0.05` |
| Archived PDF | Courier New (bold) | 14 | Red `#FE0000` | `x = pageWidth*0.1`, `y = pageHeight*0.05` |

**Color decision formula (images):**

```
mean = (parseFloat(channelStats.Red.Mean.match(/\(([\d.]+)\)/)[1])
      + parseFloat(channelStats.Green.Mean.match(/\(([\d.]+)\)/)[1])
      + parseFloat(channelStats.Blue.Mean.match(/\(([\d.]+)\)/)[1])) / 3
color = mean < 0.5 ? '#FFFF00' : '#0000FF'
```

The Mean values come from ImageMagick's string format `"0.5 (0.5)"` — the regex extracts the parenthesised normalised float (0–1 range).

---

## Notes & gotchas

1. **The `edit` node's `dataPropertyName` is a latent bug.** It is set to `={{ $('info').item.binary.data }}` which evaluates to the object `[object Object]` rather than the string `"data"`. n8n silently falls back to the `data` binary key when the property name is unresolvable. This works today because `convertToFile` always writes to `data`, but any future refactor that renames the binary slot would silently break the overlay.

2. **Single image vs. archived image placement.** The AI Agent (`gemini-3-pro-preview`) runs only for single images. Inside the archive loop, image position is hard-coded to the right-top quadrant (`x*0.6, y*0.05`). This is intentional — calling Gemini per inner file would balloon API costs for archives with many images.

3. **PDFco 24h scratch expiry.** The PDFco upload URL (step 1) is used in step 3 as the source for the overlay operation. If more than 24 hours elapse between execution (e.g. paused debug session, n8n queue backlog), the URL in `PDFco Api1.json.url` will 404 when `PDFco Api` tries to read it. Re-running the execution from the start will re-upload and generate a fresh URL.

4. **Archive format detection is extension- and mime-based.** `Code in JavaScript` checks `fileName.split('.').pop()` and `mimeType.split('/').pop()` against `['pdf', 'png', 'jpeg', 'jpg', 'webp']`. A file inside a zip named `screenshot.JPEG` (uppercase) will fail the check because `.toLowerCase()` is applied — actually it won't fail because `.toLowerCase()` is called in the filter. Files with unusual MIME types like `image/x-png` would fail because `"x-png"` is not in the allowed list. RAR archives inside a ZIP are not recursively processed.

5. **Binary key collision in `Code in JavaScript1`.** The merge node collapses multiple per-item binaries into one item. If two inner files produced the same binary key name, the later one is renamed `<key>_<index>`. This means if the archive originally contained a file whose binary key was `data` (n8n's default), after the round-trip it could appear as `data_1` in the re-archived output. The `Compression1` node uses `$json.binary_var_name` (joined with `, `) as `binaryPropertyName` — if the keys shifted, the re-archive may silently include or exclude the wrong binaries.

6. **`format detector1` fallback routes unsupported inner files back to the loop.** Output 2 (extra) wires to `Loop Over Items` input 0. This means unsupported file types inside an archive are passed through unmodified and do not reject the whole archive.

7. **`base65` is a typo.** The PDF branch's final `extractFromFile` is named `base65` (not `base64`). Functionally identical — just an artifact of the workflow editor.

8. **No Gemini call for PDFs.** Neither the single-PDF nor the archived-PDF branch uses the AI for placement. Position is always top-left area (`x*0.1, y*0.05`). This is fast and cheap but means the annotation may overlap existing content on PDFs.

9. **`format detector` output index vs. rule index.** The rules array has indices 0–3 (zip, rar, image, pdf) and the fallback is output 4. Both zip and rar map to the same target node (`data1`) via separate output wires (0 and 1). The switch does not merge them — they are just two parallel wires going to the same node.

---

## Layout (sticky-note grouping)

The workflow editor groups nodes under 11 sticky notes (spatially left-to-right):

| Sticky note | Content / label | Covers |
|---|---|---|
| `Sticky Note` | "Check type of document" | `format detector` |
| `Sticky Note1` | "If zip or rar…If image…If PDF…" (explanatory) | top-level branching description |
| `Sticky Note2` | "Image edit using n8n" | single-image band: `data`, `info`, `Prepare Image for Analysis`, `AI Agent`, `Structured Output Parser`, `Google Gemini Chat Model`, `edit`, `base64` |
| `Sticky Note3` | "PDF edit using PDF co" | single-PDF band: `data2`, `PDFco Api1`, `PDFco Api4`, `PDFco Api`, `HTTP Request`, `base65` |
| `Sticky Note4` | "Upload" | (context label — no specific nodes beyond the branch outputs) |
| `Sticky Note5` | "To be editted, it must first be uploaded in the PDFco servers as a temp file. It is deleted by default in 24 h" | PDFco scratch-space warning |
| `Sticky Note6` | "Decompress and set binary" | `data1`, `Compression`, `Code in JavaScript` |
| `Sticky Note7` | "Image edit using n8n" | archive image inner loop: `info1`, `edit1` |
| `Sticky Note8` | "PDF edit using PDF co" | archive PDF inner loop: `PDFco Api6`, `PDFco Api7`, `PDFco Api5`, `HTTP Request1` |
| `Sticky Note9` | "Check type of document" | `format detector1` |
| `Sticky Note10` | "Merge data" | `Aggregate`, `Merge`, `Code in JavaScript1`, `Compression1`, `base` |
