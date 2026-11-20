---
description: Rank MCP actions for a user intent using live catalog and discovery ladder.
---

# /agentstack:discover

## Discovery ladder (when unsure)

Mirror of `onboarding.discovery_ladder` (same list as the Cursor command).

<!-- BEGIN:AUTOGEN-DISCOVERY-LADDER-COMMAND -->
0. `/mcp/prompts/get?name=agentstack_session_setup`
1. `agents.work_next`
2. `discovery.status`
3. `discovery.search`
4. `discovery.describe`
5. `preflight.check`
<!-- END:AUTOGEN-DISCOVERY-LADDER-COMMAND -->

## Steps

1. Ask for a one-line goal.
2. Prefer `discovery.search` or live catalog filter over inventing action names.
3. Print top 5 candidate actions with required caps.
4. Point to the matching domain skill for examples.

## Related

- Skill `agentstack-discovery`
- Skill `agentstack-prefer` — MCP-first routing table
