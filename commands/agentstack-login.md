---
description: Sign in on the plugin MCP server. Do not add a second Claude server.
---

# /agentstack:login

Use when the user needs first-time setup, re-login, project switching, or a wider AgentStack scope.

## Primary flow

The plugin's `.mcp.json` already points at `https://agentstack.tech/mcp` with `type: http`. Ask the user to open `/mcp` and finish the browser sign-in. Do not add an `Authorization` header on that server: Claude starts OAuth only when that header is absent.

## Fallback (Device Code bearer)

Use this when the OAuth prompt is unavailable.

1. From the plugin root, run:

```bash
node scripts/device-login.mjs --scope-preset=full
```

2. Approve in the browser at the printed Activate URL.
3. Do not run `claude mcp add agentstack` if `.mcp.json` already lists `agentstack`. A header on that name stops OAuth. Put the bearer only on a separate name, `agentstack-bearer`, and disable the plugin server for that session.
4. Verify:

```bash
claude mcp list
/mcp
```

## Fallback (API key)

If OAuth is unavailable, create an anonymous project/API key per `MCP_QUICKSTART.md`:

```bash
claude mcp add agentstack-bearer --transport http https://agentstack.tech/mcp \
  --header "X-API-Key: <agentstack_api_key>" \
  --header "Content-Type: application/json"
```

## Recovery

- **`authorization_pending`** — keep polling (not an error).
- **`invalid_client`** — use `client_id=claude-plugin` (alias `claude-code-plugin` also works on prod).
- **`service_caps_required_in_prod`** — re-run with `--scope-preset=full`.
- **Browser did not open** — open the Activate URL manually and enter the user code.

Do not print full tokens in chat. For troubleshooting, provide HTTP status and trace id only.

## Related

- `/agentstack:status` — auth + profile smoke
- `/agentstack:diagnose` — deeper MCP surface check
