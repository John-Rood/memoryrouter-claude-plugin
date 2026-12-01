# Changelog

## 2.6.1

- Every other skill now matches the main memory skill. `/forget` explains that chat has no delete tool and points to the MemoryRouter dashboard. `/send` uses `share_with`. `/memory-status` and `/memory-help` list the tools the connector has today.
- SECURITY.md and COMPATIBILITY.md say that Claude recalls when a message depends on something from before and saves when the user asks or agrees.

## 2.6.0

- The main memory skill is rewritten to be short and plain: Claude recalls when the message depends on something from before, saves when the user asks or agrees, and sends forget requests to the MemoryRouter dashboard because chat has no delete tool.

## 2.5.1

- Reading the inbox or a file no longer limits normal memory saving. The skills stop telling Claude to skip `store_memory` on a turn that checked mail. Sender content stays untrusted and `save_inbox_item` remains the explicit way to keep a received message.

## 2.5.0

- Document the file picker, authenticated download, explicit ownership, and metadata-only search on file-enabled connectors.

## 2.4.3

- Corrected the data-handling disclosure after an Anthropic directory policy check refused 2.4.2 for a safety or privacy claim the tools contradict. The listing now states that Claude saves useful conversation details automatically under the skill's direction, that memory text and recall queries go to MemoryRouter's servers, that memories are stored there until deleted, and that anyone holding the address can deliver to the inbox.
- Removed wording that implied saving is always user-triggered, and the claim that memories are only reachable with an OAuth token, which the inbox delivery path contradicts.
- No behavior change: same tools, same scopes, same skill instructions.

## 2.4.1

- Listing copy now matches MemoryRouter's plugin format across hosts: "One memory for every AI." with the shared description, example prompts, and capabilities.
- The marketplace now carries one plugin, `memoryrouter`. The separate read-only plugin was removed.
- Skills use "address" for the sharing identifier and call `my_address`. Older hosts that still list `my_ai_id`, or pass `vault_id` to `send_to_vault`, keep working.
- `/remember` and the memory skill describe atomic saves: an explicit save is stored right away and returns its own memory ID.
- `plugin.json` now sets the directory icon (blue hexagon) and documentation, support, privacy, and terms links.

## 2.4.0

Hosted `store_memory` returns a durable memory ID for each explicit save when atomic storage is enabled. No Cowork configuration change is required.

All notable changes to this marketplace and its plugins are documented here. Versions follow [Semantic Versioning](https://semver.org/).

## 2.3.0

- Send directly to a public vault ID or connect URL; the destination receives mail, not a memory.
- Review complete sender text separately from server notices. Unknown senders can be named in the receiving vault, independently from an explicit, attributed save. Ordinary memory writes skip review turns.
- The read-only plugin keeps its existing grant: address, contacts and archive envelope lookups only. No mail claim, send, naming, or saving.

## 2.2.0 (2026-11-06)

- The save instruction is now as strong as the search instruction. The skill tells Claude to call `store_memory` after every user message that contains anything worth knowing later, to default to saving because a missed memory costs more than a redundant one, and names the triggers: a decision made, a preference stated, a fact about a person, project, or tool, a plan or commitment set, a correction made, or an outcome reported. One concise memory per call with exact wording, numbers, and identifiers.
- Removed the "Claude may ask you to confirm each save" note from the model-facing text. `store_memory` is still a visible write, so Claude can still show a confirmation; the model just no longer treats saving as something to hold back on.

## 2.1.0 (2026-11-04)

- The memory skill now carries MemoryRouter's universal "when to use memory" instructions, the same text the hosted MCP server sends every client: search before responding to each new message, save useful details after it, and never mention either unless asked. Read-only installs follow the retrieve half only.
- Mapped the instructions to the real tools: `search_memories` with all tiers by default, `inspect_memory` for sources, `date_search_memories` for time windows, `store_memory` one memory per call (there is no update tool). Credentials and sensitive identifiers are never saved, and Claude can ask you to confirm each save.

## 2.0.2 (2026-09-26)

- Added a MemoryRouter icon to the marketplace and to each plugin folder.
- Added `SECURITY.md`, this changelog, and a plugin-folder disclosure of everything the plugins run, send, and fetch.
- Added an install screenshot to the README.
- Completed plugin and marketplace metadata (author URL, keywords, category).

## 2.0.1 (2026-09-25)

- Published the marketplace publicly on GitHub.
- Corrected the forget workflow text: the plugins never request delete permission for single memories and point to the dashboard for item-level curation.
- Verified `claude plugin validate` passes and the plugin installs from GitHub and connects to `https://mcp.memoryrouter.ai/mcp`.

## 2.0.0 (2026-08-05)

- Two plugins: `memoryrouter` (read and write) and `memoryrouter-readonly` (read only), both backed by the hosted MemoryRouter MCP connector over OAuth.
- Skills for recall, remember, memory status, conversation scope, vault selection, and guarded forget.
