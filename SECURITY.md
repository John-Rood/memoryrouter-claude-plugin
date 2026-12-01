# Security Policy

## Reporting a vulnerability

Email **security@memoryrouter.ai** with a description of the issue, steps to reproduce, and the affected component (this plugin repository, the MCP server at `https://mcp.memoryrouter.ai/mcp`, or the OAuth server at `https://auth.memoryrouter.ai`). Please do not open a public GitHub issue for security reports.

We acknowledge reports within 3 business days and keep you updated until the issue is resolved.

## Scope

- The plugin manifest, `.mcp.json` file, and skills in this repository
- The hosted MemoryRouter MCP server and OAuth server this plugin connects to

## How the plugin handles data

- The plugin contains no hooks, scripts, binaries, or package installs. It is connector configuration plus Markdown skills.
- Authentication uses OAuth 2.1 with PKCE. No API key or token is stored in any file in this repository.
- The `memoryrouter` plugin requests `memories:read memories:write`. It never requests `memories:delete`.
- The connector has no delete tool. Reviewing and deleting memories happens in the dashboard at https://app.memoryrouter.ai.
- The bundled skill asks Claude to search the vault when a message depends on something from before, and to save when the user asks or says yes to an offer. Claude decides when to call these tools, and each save is a visible tool call. Mail is sent only on an explicit user request, to the address the user chose.

More detail: https://memoryrouter.ai/security and https://memoryrouter.ai/privacy.

## Supported versions

Only the latest release on the `main` branch is supported.
