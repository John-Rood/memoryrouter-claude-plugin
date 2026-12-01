# MCP compatibility

The production endpoint supports modern MCP `2026-07-28` and handshake-era versions `2025-11-25`, `2025-06-18`, and `2025-03-26` over Streamable HTTP.

| Capability | Current server | Plugin behavior |
|---|---|---|
| Discovery | `server/discover` on `2026-07-28`; `initialize` for legacy clients | Uses server instructions and advertised versions |
| Search | `search_memories`, `date_search_memories`, `inspect_memory` | Used when the message depends on something from before, with `memories:read` |
| Write | `store_memory`, atomic: returns `memory_id` on `stored` or `duplicate` | Saves when the user asks or says yes to an offer, with `memories:write`; confirms only from the returned receipt |
| Status | `memory_status`; `memory://vault/stats` and `memory://vault/recent` | Read-only report including the public sharing address |
| Sharing address | `my_address`; `share_with` takes `to` (an @handle, address or connect URL) and `content` | Shows and sends to public addresses only, on request, never the private key |
| Delete | No delete tool in chat | Directs to the dashboard at app.memoryrouter.ai; never claims a deletion |
| Project/org handle | Not in tool schema | Exact `MR_SCOPE_V1` envelope; behavioral partition only |
| Mailbox | Discover the required tools at runtime | `check_inbox` and `open_inbox_item` need both read and write; no write fallback for read-only grants. Save only via `save_inbox_item` on explicit request. |

Modern requests require `MCP-Protocol-Version`, `Mcp-Method`, matching request `_meta`, and `Mcp-Name` on named operations. The release live probe sends those fields and checks the exact catalog.

Compatibility markers reduce accidental cross-project use but are not a server-enforced authorization boundary. Use a separate OAuth-selected vault for hard isolation. Store receipts are not deletion identifiers.
