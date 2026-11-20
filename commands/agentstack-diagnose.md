---
description: Troubleshoot AgentStack MCP — health, discovery, token, surface probe.
---

# /agentstack:diagnose

Run in order; present as one Markdown table.

## Checks

1. **Health** — `GET https://agentstack.tech/api/health` (expect 200).
2. **MCP listed** — `claude mcp list` shows `agentstack` → `https://agentstack.tech/mcp`.
3. **Discovery** — `GET /mcp/actions` with Bearer (count domains; no hard-coded totals).
4. **Profile** — MCP `auth.get_profile` via `tools/call` (list-only / `discovery.list` is a **false green**).
5. **Project** — MCP `projects.get_stats` with tenant `project_id` (not ecosystem `1`).
6. **Surface** — `/mcp` in chat; one `agentstack.execute` smoke step.
7. **Bearer bridge (optional)** — from Cursor plugin checkout: `node scripts/mcp-execute.mjs auth.get_profile` when IDE MCP is unsigned but `~/.cursor/mcp.json` has Device Code Bearer.

## Output template

```
| Check       | Status | Detail |
|-------------|--------|--------|
| Health      | OK     | … |
| MCP listed  | OK     | agentstack HTTP |
| Discovery   | OK     | N actions (live GET) |
| Profile     | OK     | user_id=… |
| Project     | OK/WARN| … |
| Surface     | OK     | execute smoke passed |
| mcp-execute | OK/SKIP| auth.get_profile via HTTP bridge |
```

## When wrong

- MCP missing → `/agentstack:login`
- 401 / caps → re-run `device-login.mjs --scope-preset=full`
- Discovery low → widen scopes or re-login
- Profile fails but list OK → `service_caps=null` or unsigned plugin MCP; re-authorize or use `mcp-execute` bridge
