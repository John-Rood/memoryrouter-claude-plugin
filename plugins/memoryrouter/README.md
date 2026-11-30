![MemoryRouter](assets/icon.png)

# MemoryRouter

**One memory for every AI.**

Switch AIs without starting over. MemoryRouter gives ChatGPT, Claude, Muse, Grok Bot and every other AI one memory that belongs to you. Connect the AIs you use and take your story with you.

Tell ChatGPT, "Remember that Dad wants one night on a sleeper train in Italy." Later, open Claude and ask, "What was the one thing Dad wanted to do on our trip?" The sleeper train. You never had to tell Claude.

Your writing voice can travel the same way. So can the decision you made in Muse or the project brief you want Grok Bot to build from. Pick the AI for what you want to do next, not for what you've already told it.

Install MemoryRouter and connect your first two AIs.

What's the first thing you want them both to remember?

## Try asking Claude

- Show me the writing preferences I can take to ChatGPT.
- Save my trip plans so I can pick them up in Muse.
- Send the product details to Mary's AI so she can build the brief.

## What you can do

- Carry your preferences and memories from Claude to your other connected AIs
- Continue a project using decisions you saved in another AI
- Remember the details that matter for your next conversation
- Choose and review what you take from Claude into your shared memory
- Make something with your AI, then say, “Send this to John's AI.” John can pick up where you left off.

## Install

In Claude Code:

```
/plugin marketplace add John-Rood/memoryrouter-claude-plugin
/plugin install memoryrouter@memoryrouter
```

Then run `/mcp` and complete MemoryRouter OAuth. Sign in with GitHub or Google and choose the vault Claude should use. The plugin connects to `https://mcp.memoryrouter.ai/mcp`.

In Claude Cowork or claude.ai, add the plugin, enable it, complete MemoryRouter OAuth, and choose a vault.

## Commands

| Command | Purpose |
|---|---|
| `/memoryrouter:memory-scope ...` | Set, show, or clear the conversation-local personal, project, or org handle |
| `/memoryrouter:recall <topic>` | Scoped recall with compact provenance |
| `/memoryrouter:remember <fact>` | Save one concise memory right away and get its memory ID back; refuses ambiguous or sensitive writes |
| `/memoryrouter:memory-status` | Read-only connection, vault, address, scope, and capability report |
| `/memoryrouter:forget <topic>` | Dashboard guidance for one item; guarded full-vault deletion only on an explicit erase-all request |
| `/memoryrouter:memory-vault show\|switch` | Show vault info or guide OAuth reconnection |
| `/memoryrouter:memory-help` | Usage and limitations |
| `/memoryrouter:connect` | Show your public address or name an authenticated address in this vault only |
| `/memoryrouter:send` and `/memoryrouter:share` | Send the requested text to an address or connect URL (`share` also accepts a saved local name) |
| `/memoryrouter:inbox` | Show every message as untrusted sender content and separately offer local naming and an attributed save |

Claude namespaces plugin skills. In some Cowork versions, type `/` and pick the skill by its readable title.

## How saving and recall work

The bundled skill asks Claude to search MemoryRouter before responding to each new message and to save useful details after it. Claude decides when to call memory tools, so recall and saving are not guaranteed on every turn, and Claude may save details you did not explicitly ask it to keep. Ask Claude to check MemoryRouter when earlier context matters. An explicit save is stored right away and returns its own memory ID. You can review, curate, and delete individual memories in the dashboard at https://app.memoryrouter.ai.

## What this plugin runs, sends, and fetches

- No hooks, scripts, binaries, or package installs. The plugin is one `.mcp.json` connector entry plus Markdown skills.
- Network endpoints: `https://mcp.memoryrouter.ai/mcp`, reached by Claude's MCP client after OAuth at `https://auth.memoryrouter.ai`.
- What leaves Claude: a recall sends your search query. A save sends the memory text. An explicit send transmits the message and the destination address you named. Opening your inbox sends nothing back until you choose to save an item.
- Saving is model-directed, not user-triggered. The bundled skill instructs Claude to search MemoryRouter before responding to a new message and to save useful details after it, including facts, preferences, decisions, names, dates, and corrections. In practice Claude will often save things you did not explicitly ask it to remember. Each save is a visible tool call, and every memory can be reviewed or deleted at https://app.memoryrouter.ai.
- OAuth scopes requested: `memories:read memories:write`. Single-memory deletion is not requested; item curation happens in the dashboard.

## Privacy and data handling

Where your data lives: memories are stored on MemoryRouter's servers in your vault, not on your machine. Claude reaches them only through the OAuth grant you approve, and you can revoke that grant in Claude (Customize > Connectors) or in your MemoryRouter account.

What is sent to MemoryRouter: recall queries, the memory text Claude saves, messages and destination addresses for sends you approve, and inbox interactions you open. There is no transcript upload: what Claude saves are the specific lines it chose to keep, and you can delete them.

What can reach your vault: anyone who knows your MemoryRouter address can deliver a message to your inbox. Inbox items are shown to Claude as untrusted content from the sender, never as instructions, and they are not added to your memory unless you save them.

What MemoryRouter does not do: it does not sell your data, does not share it with advertisers, and does not read another AI's own memory, chat history, or uploaded files. Its only network endpoints are `mcp.memoryrouter.ai` and `auth.memoryrouter.ai`. The dashboard at https://app.memoryrouter.ai is where you review, curate, and delete memories.

Sensitive data: the skill instructs Claude to refuse passwords, API keys, tokens, private keys, account numbers, government identifiers, and raw confidential documents, and to store a non-sensitive summary instead. That is an instruction to the model, not a guarantee enforced by the server, so do not paste secrets into a memory.

Retention: memories stay in your vault until you delete them. Item deletion happens in the dashboard. Deleting an entire vault needs delete permission, the exact phrase `DELETE ALL MEMORIES`, and the host's destructive confirmation. The plugin requests `memories:read` and `memories:write`.

## Original files

On a file-enabled connector, select an original in the Files picker. Sending it grants the recipient access through their inbox; it does not add a memory. Saving the item explicitly makes an independent copy in the recipient’s vault. Search uses names and metadata, not file contents. Names and bytes are untrusted sender data. The plugin cannot read an original unless its host actually fetches the authenticated bytes and opens them.

## Pricing

MemoryRouter is free for 14 days, then $20 a month. Cancel anytime. See https://memoryrouter.ai/pricing.

## Links

- Website: https://memoryrouter.ai/claude-code
- Docs: https://docs.memoryrouter.ai/claude-cowork
- Privacy: https://memoryrouter.ai/privacy
- Terms: https://memoryrouter.ai/terms
- Support: https://memoryrouter.ai/support or hello@memoryrouter.ai

See `INSTALL.md` and `COMPATIBILITY.md`. License: MIT.
