# Plunko for AI agents

Plunko covers every company in Norway, with roles, annual accounts and events such as new CEOs, address changes and bankruptcies. This plugin connects your agent to Plunko's hosted MCP server, so it can:

- search Norwegian companies by industry, municipality, size and events
- look up one company by organisation number
- save a search as a table in your Plunko workspace, and add rows to it
- follow signals for the companies you care about
- enrich table rows with company data, after you confirm the cost

Requires a Plunko account ([plunko.no](https://plunko.no)). Answers are in Norwegian.

## Install

| Agent | How |
| --- | --- |
| Claude Code | `/plugin install plunko --marketplace Codehagen/plunko-agent` |
| Cursor | Install **Plunko** from the Cursor Marketplace |
| Grok Bot | **Connect apps** → Plunko |
| Grok Build | `grok plugin marketplace add Codehagen/plunko-agent`, then `grok plugin install plunko` |
| Gemini CLI | `gemini extensions install https://github.com/Codehagen/plunko-agent` |
| Hermes Agent | `hermes plugins install plunko`, then `hermes plugins enable plunko` |
| Claude and ChatGPT | Add `https://plunko.no/api/mcp` as a custom connector |

Any other MCP client can use the server directly:

```json
{
  "mcpServers": {
    "plunko": { "url": "https://plunko.no/api/mcp" }
  }
}
```

## What is in this repository

| Path | What |
| --- | --- |
| `mcp.json`, `plugin.json` | Agent Plugins v1 package (Hermes, Cursor) |
| `.cursor-plugin/` | Cursor Marketplace and Grok Bot |
| `.claude-plugin/` | Claude Code plugin and marketplace |
| `.grok-plugin/` | Grok Build plugin and marketplace |
| `gemini-extension.json` | Gemini CLI extension |
| `skills/plunko/` | What Plunko does and three prompts to try |

There is no local code. Every tool call goes to Plunko's hosted server at `https://plunko.no/api/mcp`.

## What the plugin does on your machine and network

- No local code, no shell commands and no background processes. Every tool call goes over HTTPS to `https://plunko.no/api/mcp`.
- Sign-in is OAuth in the browser. Your agent stores the access and refresh token the way it stores any MCP sign-in; the plugin never reads tokens or files itself.
- Write tools create tables, add rows and save signals in your Plunko workspace. No tool deletes anything.
- Enrichment uses credits from your Plunko workspace. `foresla_berikelse` shows the cost first, and `bekreft` only runs with the one-time code from that proposal.
- In Hermes the server is marked `untrusted`, so Hermes asks before each tool call until you choose to allow it.
- No telemetry beyond the requests the tools make.

## Sign-in

OAuth 2.1 with PKCE. The first time the agent calls Plunko, a browser opens to sign in. On the consent page you choose what the agent may do: read (always on), write and enrich. Nothing is ever deleted. Remove the connection under Settings → Connected apps in Plunko.

## Links

- Documentation: https://plunko.no/integrasjoner/api
- Privacy: https://plunko.no/personvern
- Terms: https://plunko.no/vilkar
- Support: https://plunko.no/kontakt

## License

MIT
