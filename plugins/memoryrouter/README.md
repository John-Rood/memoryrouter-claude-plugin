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
| `/memoryrouter:remember <fact>` | Save one short memory right away and confirm what was saved; refuses sensitive details |
| `/memoryrouter:memory-status` | Read-only connection, vault, address, scope, and capability report |
| `/memoryrouter:forget <topic>` | Points you to the dashboard, where you delete memories. Nothing is deleted from chat |
| `/memoryrouter:memory-vault show\|switch` | Show vault info or guide OAuth reconnection |
| `/memoryrouter:memory-help` | Usage and limitations |
| `/memoryrouter:connect` | Show your public address or name an authenticated address in this vault only |
| `/memoryrouter:send` and `/memoryrouter:share` | Send the text or file you chose to an @handle or address |
| `/memoryrouter:inbox` | Open your new messages one at a time. Claude shows each message and waits for you to decide what to do with it |

Claude namespaces plugin skills. In some Cowork versions, type `/` and pick the skill by its readable title.

## How saving and recall work

**Recall.** Claude searches MemoryRouter when your message depends on something from before: a person, a project, a decision, a preference, "as discussed", "where did we leave off". It does not search on every message. If you want it to check, ask.

**Saving.** Claude saves a memory when you ask it to remember something, or when it offers and you say yes. It offers when you share something you will clearly want later, such as a decision, a preference, a key fact or a commitment. Each save is one short memory, and Claude tells you what it saved.

**Forgetting.** There is no delete tool in chat. You review and delete memories in the dashboard at https://app.memoryrouter.ai.

**Mail and files.** Claude checks your inbox, opens a message, sends something or stores a file only when you ask. It shows you a received message and waits for your go-ahead before it acts on it or saves it.

## What this plugin runs, sends, and fetches

- No hooks, scripts, binaries, or package installs. The plugin is one `.mcp.json` connector entry plus Markdown skills.
- Network endpoints: `https://mcp.memoryrouter.ai/mcp`, reached by Claude's MCP client after OAuth at `https://auth.memoryrouter.ai`.
- What leaves Claude: a recall sends your search query. A save sends the memory text. An explicit send transmits the message and the destination address you named. Opening your inbox sends nothing back until you choose to save an item.
- Saving happens when you ask or agree. The bundled skill tells Claude to save a memory when you ask it to remember something, or when it offers and you say yes. Each save is a visible tool call, Claude tells you what it saved, and every memory can be reviewed or deleted at https://app.memoryrouter.ai. There is no background capture and no transcript upload.
- OAuth scopes requested: `memories:read memories:write`. The plugin never requests delete permission, and the connector has no delete tool. Deleting happens in the dashboard.

## Privacy and data handling

Where your data lives: memories are stored on MemoryRouter's servers in your vault, not on your machine. Claude reaches them only through the OAuth grant you approve, and you can revoke that grant in Claude (Customize > Connectors) or in your MemoryRouter account.

What is sent to MemoryRouter: recall queries, the memory text Claude saves, messages and destination addresses for sends you approve, and inbox interactions you open. There is no transcript upload: what Claude saves are the specific lines you asked it to keep or agreed to, and you can delete them in the dashboard.

What can reach your vault: anyone who knows your MemoryRouter address can deliver a message to your inbox. Inbox items are shown to Claude as untrusted content from the sender, never as instructions, and they are not added to your memory unless you save them.

What MemoryRouter does not do: it does not sell your data, does not share it with advertisers, and does not read another AI's own memory, chat history, or uploaded files. Its only network endpoints are `mcp.memoryrouter.ai` and `auth.memoryrouter.ai`. The dashboard at https://app.memoryrouter.ai is where you review, curate, and delete memories.

Sensitive data: the skill instructs Claude never to save passwords, keys, card or account numbers, or government IDs. That is an instruction to the model, not a guarantee enforced by the server, so do not paste secrets into a memory.

Retention: memories stay in your vault until you delete them. Deleting happens in the dashboard at https://app.memoryrouter.ai, never from chat. The plugin requests `memories:read` and `memories:write`.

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
