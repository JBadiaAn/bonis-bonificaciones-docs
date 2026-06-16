# `bonificaciones.end_process(user,attachments)`

> **WARNING: INACTIVE — STUB / WIP**
> This workflow is archived, inactive, and contains only a single disabled node. It does nothing when called. Do not integrate it into the pipeline until it is completed and activated.

| Field | Value |
|---|---|
| Workflow id | `dEe9FPmtr7kuK2Al` |
| n8n instance | flows1.basetis.com |
| Active | **NO** |
| Archived | **YES** (`isArchived: true`) |
| Stub | **YES** — single node, disabled, no connections, no trigger |
| Node count | 1 (no trigger node, no connections) |
| Trigger | none declared (`executeWorkflowTrigger` absent) |
| Credentials | `gmailOAuth2` — `Gmail automation@basetis.example` (id `fSiqhTVfG7VmxglY`) |
| External services | Gmail (intended) |
| Created | 2025-11-16 |
| Last updated | 2025-11-16 |
| Version counter | 4 |
| Project | `Producción` (`pMfqqRQs2QVtKEiA`) |
| Called by | nobody — not yet wired into [`bonificaciones.run`](run.md) |
| Calls | none |

---

## Inputs

No `executeWorkflowTrigger` node is present. The workflow has no declared input schema. The workflow name `bonificaciones.end_process(user,attachments)` implies two intended inputs:

| Field | Type | Notes |
|---|---|---|
| `user` | object | Odoo employee record — same shape as used by `analyze` and `run`; expected fields include `work_email` and `display_name` |
| `attachments` | array | List of attachment records processed during the run — likely the same per-attachment verdict objects stored in `bonificaciones.tmp` |

These are inferred from the name and from the partial email template in the single node (see below). They are **not declared** anywhere in the workflow JSON.

---

## The single node: `notify-invalid`

| Field | Value |
|---|---|
| Node id | `c6b2d7d0-357a-4318-a69e-240519dd54c5` |
| Node name | `notify-invalid` |
| Type | `n8n-nodes-base.gmail` v2.1 |
| Position | `[-80, 128]` |
| **Disabled** | **YES** (`disabled: true`) |
| Credential | `gmailOAuth2` id `fSiqhTVfG7VmxglY` (`Gmail automation@basetis.example`) |

This is a Gmail send-message node. Despite the workflow name implying an end-of-process hook, the only node present is a KO notification email — it notifies an individual employee that a specific attachment failed validation and instructs them to replace it.

### Email template (as stored in the node)

- **To:** `{{ $json.user.work_email }}`
- **Subject:** `Accio requerida: Corregir evidencia de bonificacio ({{ $json.month }} {{ $json.year }})` (rendered from an emoji-prefixed Catalan string: `⚠️ Acció requerida: Corregir evidència de bonificació`)
- **BCC:** `revisor@basetis.example`
- **Reply-To:** `revisor@basetis.example, responsable2@basetis.example`
- **Sender name:** `Bonificació`
- **Attribution footer:** disabled (`appendAttribution: false`)

The HTML body reads (translated from Catalan):

> Hello `{{ $json.user.display_name }}`,
>
> Our automatic review system has detected a problem with one of the files you attached for the R&D&I bonifications.
>
> **What to review?**
> Hour sheet for: `{{ $json.month }} {{ $json.year }}`
> File name: `{{ $json.attachment.name }}`
>
> **Reason for the error:** *(empty — not yet filled in)*
>
> **What you must do:**
> 1. Go to your hour sheet for `{{ $json.month }}`, on the "Bonificació" tab.
> 2. Replace the file `{{ $json.attachment.name }}` with a screenshot in image format.
> 3. Make sure the new image shows your name, project name, and date.
>
> Thank you for your collaboration!

The `ko_reason` field from [`bonificaciones.analyze`](analyze.md) was apparently intended to fill the **Reason for the error** paragraph — it is present in the template as an empty `<p></p>` placeholder.

The node references `$json.attachment.name` and `$json.month` / `$json.year` directly, suggesting the workflow expects those fields at the top level of each input item.

---

## High-level flow

```
(no trigger)
   │
   ▼
notify-invalid  [DISABLED]  (Gmail send — per-attachment KO email)
```

No connections exist. No trigger node. If called via `executeWorkflow`, n8n would receive an empty result.

---

## Honest assessment: stub / WIP

This workflow was created on 2025-11-16 and last modified on the same day (version 4, suggesting a few quick saves). It was archived and never activated.

**What was it meant to become** (speculation based on name + node content):

The name `bonificaciones.end_process(user,attachments)` strongly suggests an end-of-run hook — a step [`bonificaciones.run`](run.md) would call after processing all attachments for an employee's monthly timesheet. The intended behavior was probably one or more of:

1. **Send KO notifications** — email the employee for each attachment that failed validation, asking them to re-upload a corrected image. The `notify-invalid` node is the only artifact of this intent.
2. **Mark the month as complete in Odoo** — write a status field back to the timesheet or employee record (pure speculation, no node evidence).
3. **Send a summary to the process owner** — a single digest email listing all OK/KO outcomes for the run (speculation; BCC to `revisor@basetis.example` on the KO mail hints at an oversight/audit role).

The `ko_reason` integration with the email template was partially started — the reason paragraph exists but is empty. The "error reason" text from `analyze` was never wired in. The workflow was likely abandoned mid-construction.

**Is this recently-started WIP or abandoned stub?**

It looks like a recently-started WIP that was abandoned early. The version counter (4) suggests the author saved it a few times before stopping. There is no evidence of a second node ever having been added (no orphaned connection entries in the JSON). The most likely scenario is that the feature was deprioritised and the workflow was archived to keep the canvas clean.

---

## Notes & gotchas

- **Not called by `run`**: [`bonificaciones.run`](run.md) does not reference this workflow id. Activating this workflow without wiring it into `run` has no effect.
- **No trigger node**: without an `executeWorkflowTrigger`, n8n cannot call this as a sub-workflow. Adding one is the minimum viable change to make it callable.
- **Email template references `$json.attachment` (singular)**: the workflow name says `attachments` (plural). If the intended design was one call per run (not one call per attachment), the template needs to be restructured to loop over multiple attachments or emit one email per KO item.
- **Empty error-reason paragraph**: the `ko_reason` field from `analyze` was never wired into the email body. The paragraph reads as blank to the recipient.
- **Disabled node**: even if a trigger were added and the workflow activated, the `notify-invalid` node is disabled and would be skipped.
- **Credential assumed functional**: the Gmail credential `fSiqhTVfG7VmxglY` (`automation@basetis.example`) is used by other workflows in the suite. It is likely valid but has not been tested in this context.
- **`isArchived: true`**: the workflow is archived in n8n, which means it is hidden from the default workflow list. It must be un-archived before it can be activated.

---

## External services

| Service | Node | Operation | Credential |
|---|---|---|---|
| Gmail | `notify-invalid` (disabled) | `sendMessage` | `gmailOAuth2` id `fSiqhTVfG7VmxglY` |

---

## Sticky-note layout

No sticky notes. One ungrouped, disabled node on the canvas.
