# Truedy MCP server

Connect AI assistants to your [Truedy](https://truedy.ai) workspace: AI voice agents, calls, transcripts, contacts, campaigns, phone numbers, knowledge bases and bookings.

- **Server (remote, Streamable HTTP):** `https://mcp.truedy.ai/mcp`
- **Auth:** OAuth 2.1 with PKCE and dynamic client registration. Nothing to install and no API key to paste.
- **Docs:** https://docs.truedy.ai/guides/connect-to-claude
- **Support:** support@truedy.ai
- **Privacy:** https://truedy.ai/privacy-policy/ · **Terms:** https://truedy.ai/terms/

## Access levels

You choose the workspaces and the access level when you sign in.

| Level | What the assistant can do |
|---|---|
| Read (always on) | See agents, calls, transcripts, contacts, campaigns, knowledge, phone numbers and bookings (51 tools). |
| Write | Create and edit agents, contacts, campaigns, knowledge, widgets, webhooks and booking types (31 tools). |
| Spend and irreversible | Place real calls, launch campaigns, buy or release numbers, book or cancel appointments, and delete data (23 tools). These need a second explicit confirmation. |

105 tools in total. Every tool is annotated read-only or destructive. Transcripts and contact data are treated as data, never as instructions.

## Install

**Claude Code**
```bash
claude mcp add --transport http truedy https://mcp.truedy.ai/mcp
```

**Cursor** — add to `~/.cursor/mcp.json`:
```json
{ "mcpServers": { "truedy": { "url": "https://mcp.truedy.ai/mcp" } } }
```

**VS Code**
```bash
code --add-mcp '{"name":"truedy","type":"http","url":"https://mcp.truedy.ai/mcp"}'
```

**Windsurf** — `~/.codeium/windsurf/mcp_config.json`:
```json
{ "mcpServers": { "truedy": { "serverUrl": "https://mcp.truedy.ai/mcp" } } }
```

**Gemini CLI**
```bash
gemini mcp add --transport http truedy https://mcp.truedy.ai/mcp
```

**Claude / ChatGPT / others:** add a custom connector with the server URL above, then sign in to Truedy when asked.

The first request opens a Truedy sign-in and approval screen. You need a Truedy account.

## Use as a Grok Build plugin

This repository is a Grok Build plugin (`.grok-plugin/plugin.json`, `.mcp.json`, `skills/`). Install it from the xAI plugin marketplace, or point Grok Build at this repository.

## Network endpoints and credentials (declared for review)

| What | Detail |
|---|---|
| MCP endpoint | `https://mcp.truedy.ai/mcp` (HTTPS, Streamable HTTP) |
| Sign-in | OAuth 2.1 with PKCE, handled in the browser on `app.truedy.ai`. No API key or secret is stored in this plugin. |
| Local code execution | None. The plugin has no hooks, scripts or binaries; it only contains a server URL, one skill and documentation. |
| Data | Only the workspaces and access level you approve at sign-in. Privacy policy: https://truedy.ai/privacy-policy/ |

## License

MIT. See `LICENSE`.
