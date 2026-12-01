---
name: memory-help
description: This skill should be used when the user invokes /memory-help or asks how to use the MemoryRouter plugin commands, scopes, vault selection, read-only mode, or current limitations.
disable-model-invocation: true
metadata:
  version: "2.6.1"
---

# MemoryRouter Help

Show this concise command guide:

- `/memoryrouter:memory-scope personal|project <handle>|org <handle>|show|clear`
- `/memoryrouter:recall <topic> [--legacy]`
- `/memoryrouter:send`, `/memoryrouter:share`, `/memoryrouter:connect`, `/memoryrouter:inbox`: send to an address or local name, manage a private name, or review incoming mail. Naming and saving mail are separate and optional.
- `/memoryrouter:remember <durable fact or decision>`
- `/memoryrouter:memory-status`
- `/memoryrouter:forget <topic>`: explains that deletion happens in the dashboard
- `/memoryrouter:memory-vault show|switch`

Explain that Cowork memory behavior is model-directed and this MemoryRouter package installs no deterministic capture hook. Claude recalls when a message depends on something from before, and saves when the user asks or says yes to an offer. Writes need `memories:write`. The current server supports modern `server/discover`, search, store, status and resources. It has no delete tool and no hard project isolation, so deletion uses the dashboard and strict isolation uses separate vaults.
