---
name: update-n8n-docs
description: Refresh the markdown documentation for an n8n workflow under n8n/workflows/ by reading the live workflow via MCP and rewriting the matching file. Invoke after any successful n8n_update_partial_workflow or n8n_update_full_workflow call, or when the user asks to document a workflow for the first time. Takes a workflow ID (and optionally an instance hint: flows1 or cloud).
---

# Update n8n Workflow Docs

Refreshes `n8n/workflows/<workflow-id>.md` from the live workflow definition, and updates the index at `n8n/workflows/README.md`.

## Inputs

- **workflow_id** (required): the n8n workflow ID, e.g. `eezrW0KfU0rRG9M4`
- **instance** (optional): `flows1` (default) or `cloud`. If omitted, try `flows1` first, fall back to `cloud` on 404.

## Steps

1. **Fetch the live workflow** (returns full JSON with nodes, connections, settings).
   - For `flows1`: `mcp__n8n-mcp__n8n_get_workflow` with `id: <workflow_id>`
   - For `cloud`: `mcp__n8n-cloud__n8n_get_workflow` with `id: <workflow_id>`
   - If the local stdio MCP is not connected, fall back to a curl against `${N8N_API_URL}/workflows/{id}` with header `X-N8N-API-KEY` from `.mcp.json`.

2. **Extract the structured info**:
   - Workflow name (from `name`)
   - Webhook trigger path (from any `n8n-nodes-base.webhook` node's `path` parameter)
   - Node list with types — keep ordering by visual position when possible
   - IF node branches and which downstream nodes each branch reaches
   - Sub-workflow calls (`n8n-nodes-base.executeWorkflow`) — capture the called workflow ID and `waitForSubWorkflow` flag
   - Credential references (just IDs and types — never paste credential secrets)
   - External integrations: Odoo nodes (model + operation), HTTP Request URLs, Gemini/LLM nodes
   - Final response shape if there's a `respondToWebhook` node

3. **Write `n8n/workflows/<workflow_id>.md`** using this template:

   ```markdown
   # <Workflow Name>

   - **Workflow ID**: <id>
   - **Instance**: flows1 | cloud
   - **Webhook path**: /<path> (or "called as sub-workflow")
   - **Last refreshed**: <YYYY-MM-DD>

   ## Purpose

   <One paragraph: what this workflow does and who triggers it>

   ## Trigger inputs

   <Webhook payload shape or upstream caller>

   ## Node graph

   <Ordered list of nodes. For IF nodes show both branches. For sub-workflow calls
   note the called workflow ID and whether it waits.>

   ## External integrations

   <Odoo models + operations, Gemini/LLM calls, HTTP endpoints, sub-workflows>

   ## Output

   <Response shape returned to caller (if applicable)>

   ## Known constraints

   <UI-only steps, credential dependencies, race conditions, anything non-obvious>
   ```

4. **Update `n8n/workflows/README.md`**: add or refresh the row in the inventory table with the workflow file, name, ID, instance, and today's date. Remove the placeholder row `_(none yet …)_` once at least one workflow is documented.

5. **Report back**: filename written, whether it was a new file or refresh, and one-line diff summary (e.g. "added 2 nodes, removed 1 IF branch").

## Constraints

- **Never paste credentials, API keys, or webhook secrets** into the markdown. Reference credentials by ID and type only.
- **Do not invent fields**. If the live workflow does not have a `respondToWebhook` node, omit the "Output" section rather than guessing.
- **Verify before claiming**: if the MCP call returns an error or empty workflow, stop and report — do not write a stub file.
- **Today's date**: read from the system, not from training knowledge.
