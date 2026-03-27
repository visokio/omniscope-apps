---
name: omniscope-ops
description: Safely create Omniscope projects and execute workflows via MCP tools or direct REST calls.
---

# Omniscope Operations Skill

Use this skill when a user asks to create projects, read/update workflow parameters, execute workflows, or monitor jobs in Omniscope.

## Safety defaults

Always follow these constraints unless the user explicitly asks otherwise:

1. **Never run destructive actions without confirmation** (for example `cancel_existing=true`, deleting lambda copies, or bulk parameter updates).
2. **Prefer `dry_run` first** for execution and parameter updates when available.
3. **Restrict scope to approved project prefixes** (for example `/_global_`, `/mcptest`).
4. **Use least-privilege credentials** and never print secrets in the chat.
5. **Validate project paths** before execution (`/<folder>/<project>.iox`).
6. **Report exact API/tool payloads and responses** in a compact summary.

## Preferred path: MCP (workflow)

If the `omniscope-workflow` MCP server is available, prefer MCP tools from `omniscope-workflow-mcp`:

- `workflow_get_parameters`
- `workflow_update_parameters`
- `workflow_execute`
- `workflow_execute_lambda`
- `workflow_get_job_state`

Recommended flow:

1. `workflow_get_parameters` to inspect current parameters.
2. (Optional) `workflow_update_parameters` with `dry_run: true`, then real update.
3. `workflow_execute` or `workflow_execute_lambda`.
4. Poll with `workflow_get_job_state` until terminal state (`COMPLETED`, `FAILED`, `CANCELLED`).

## Direct REST fallback (when MCP is unavailable)

### Workflow API examples

- Execute workflow:
  - `POST {OMNI_BASE_URL}/{project_path}/w/execute`
- Execute lambda workflow:
  - `POST {OMNI_BASE_URL}/{project_path}/w/lambda/execute`
- Poll job state:
  - `GET  {OMNI_BASE_URL}/{project_path}/w/job/{jobId}/state`
- Read parameters:
  - `GET  {OMNI_BASE_URL}/{project_path}/w/param`
- Update parameters:
  - `POST {OMNI_BASE_URL}/{project_path}/w/updateparams`

Use basic auth only when required, e.g. `Authorization: Basic <base64(user:pass)>`.

### Project API example

To create a project from a template:

- `POST {projectApiBaseUrl}/create`
- Payload:

```json
{
  "name": "example-project",
  "templateId": "Import data file",
  "parameters": {
    "File source": "example.csv"
  }
}
```

For embedded uploads, place files in `<project>.iox.data/embed/` before `/create` and pass the embedded filename.

## Response template

When completing a task, provide:

- Mode used: `MCP` or `Direct REST`
- Target project path
- Operations run (in order)
- Job ID and final state (if execution happened)
- Any safety checks performed
- Next action suggestion
