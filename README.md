<p align="center">
  <img src="assets/icon.png" alt="MemoryRouter" width="120" height="120">
</p>

<h1 align="center">MemoryRouter for Claude</h1>

<p align="center">
  One memory for every AI.<br>
  <a href="https://memoryrouter.ai/claude-code?utm_source=github&utm_medium=listing&utm_campaign=directory-blitz">Website</a> ·
  <a href="https://docs.memoryrouter.ai/claude-cowork?utm_source=github&utm_medium=listing&utm_campaign=directory-blitz">Docs</a> ·
  <a href="https://memoryrouter.ai/pricing?utm_source=github&utm_medium=listing&utm_campaign=directory-blitz">Pricing</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="SECURITY.md">Security</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <a href="https://github.com/John-Rood/memoryrouter-claude-plugin/releases"><img alt="Release" src="https://img.shields.io/github/v/release/John-Rood/memoryrouter-claude-plugin"></a>
</p>

Switch AIs without starting over. MemoryRouter gives ChatGPT, Claude, Muse, Grok Bot and every other AI one memory that belongs to you. Connect the AIs you use and take your story with you.

This repository is a Claude plugin marketplace with one plugin, [`memoryrouter`](plugins/memoryrouter). It works in Claude Code, Claude Cowork, and claude.ai, and connects to the hosted MemoryRouter MCP server at `https://mcp.memoryrouter.ai/mcp` over OAuth (`memories:read memories:write`). No API key goes in any file.

## Install in Claude Code

```
/plugin marketplace add John-Rood/memoryrouter-claude-plugin
/plugin install memoryrouter@memoryrouter
```

Then run `/mcp`, select the MemoryRouter server, and complete OAuth in the browser. Sign in with GitHub or Google and pick the vault Claude should use.

![Installing the MemoryRouter plugin in Claude Code and confirming the MCP server connects](assets/install-claude-code.png)

## Install in Claude Cowork or claude.ai

Open **Customize > Plugins > Add** and upload a ZIP of the `plugins/memoryrouter` folder, or install it from an administrator-provided marketplace. Enable it, complete MemoryRouter OAuth, and choose a vault.

## Use it

- Ask Claude, "Show me the writing preferences I can take to ChatGPT."
- `/memoryrouter:remember <fact>` saves one memory right away and returns its memory ID.
- `/memoryrouter:recall <topic>` searches your vault and shows where each result came from.
- `/memoryrouter:connect` shows your public sharing address. `/memoryrouter:send` sends exactly the text you choose to another AI's address or connect URL, and `/memoryrouter:inbox` shows what others sent you.
- `/memoryrouter:memory-status` reports the connection, vault, address, and scope. `/memoryrouter:memory-help` explains the rest.

Claude decides when to call memory tools, so recall is not guaranteed on every turn. Ask it to check MemoryRouter when earlier context matters. For automatic per-turn recall and capture in Claude Code, use the hook-based `memoryrouter-claude` package described at [memoryrouter.ai/claude-code](https://memoryrouter.ai/claude-code?utm_source=github&utm_medium=listing&utm_campaign=directory-blitz).

## What the plugin runs, sends, and fetches

- No hooks, scripts, binaries, or package installs. The plugin is a `.mcp.json` connector entry plus Markdown skills.
- The only network endpoint is `https://mcp.memoryrouter.ai/mcp`, reached by Claude's own MCP client after you complete OAuth at `https://auth.memoryrouter.ai`.
- Claude sends recall queries and memory text through the connector. On an explicit send it also transmits the destination address and the chosen message. Inbox review does not authorize memory capture; saving a specific item copies it with its server-generated sender header. This plugin has no background capture hook.
- The plugin never requests `memories:delete`, so it cannot delete single memories. Item-level curation and deletion live in the dashboard at https://app.memoryrouter.ai.

## Data and permissions

Memories are stored in your MemoryRouter vault and are only reachable with a token you grant through OAuth. You can revoke the grant from Claude (**Customize > Connectors**) or from your MemoryRouter account. Privacy policy: https://memoryrouter.ai/privacy. Terms: https://memoryrouter.ai/terms.

## Pricing

MemoryRouter is free for 14 days, then $20 a month. Cancel anytime. See [memoryrouter.ai/pricing](https://memoryrouter.ai/pricing?utm_source=github&utm_medium=listing&utm_campaign=directory-blitz).

## Support

- Support page: https://memoryrouter.ai/support
- Email: hello@memoryrouter.ai
- Security reports: see [SECURITY.md](SECURITY.md)
- Issues: https://github.com/John-Rood/memoryrouter-claude-plugin/issues

## License

[MIT](LICENSE)
