# Omniscope Codex Plugin

Simple Codex plugin for Omniscope that supports:

- Workflow operations through MCP (recommended), using `omniscope-workflow-mcp`
- Direct REST fallback for Workflow API and Project API calls

## Structure

```text
omniscope-codex-plugin/
├─ .codex-plugin/plugin.json   # Required Codex plugin manifest
├─ .mcp.json                   # MCP server wiring
└─ skills/
   └─ omniscope-ops/SKILL.md   # Safe operating workflow for Codex
```

## Quick start (local)

1. Build the MCP server from this repo:

```bash
cd omniscope-workflow-mcp
npm install
npm run build
```

2. Edit `omniscope-codex-plugin/.mcp.json` and set your Omniscope environment values.
3. Install/use the plugin in Codex from this folder (see OpenAI Codex plugin docs).

## Notes

- The plugin intentionally keeps scope small: one skill + one MCP server mapping.
- Workflow actions are expected to run via MCP tools where possible.
- Project creation is documented as direct REST fallback in the skill.
