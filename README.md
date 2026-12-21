# Plunko for AI agents

[![M8ven Score](https://m8ven.ai/badge/mcp/codehagen-plunko-agent-8achau?v=a34df59ea1cf6d4dd919607e4a467e9d)](https://m8ven.ai/mcp/codehagen-plunko-agent-8achau?s=readme)

Plunko covers every company in Norway, with roles, annual accounts and events such as new CEOs, address changes and bankruptcies. The data comes from many sources: public registers, the companies' own websites and more. This plugin connects your agent to Plunko's hosted MCP server, so it can:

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
| Hermes Agent | See [Hermes Agent](#hermes-agent) below |
| Claude and ChatGPT | Add `https://plunko.no/api/mcp` as a custom connector |

Any other MCP client can use the server directly:

```json
{
  "mcpServers": {
    "plunko": { "url": "https://plunko.no/api/mcp" }
  }
}
```

## Command line

```bash
npx plunko
```

Opens a start screen where you can search Norwegian companies (Node 24 or newer). Agents and scripts can run the commands directly and get JSON. See `npx plunko help`.

## Hermes Agent

Hermes does not start OAuth by itself for a remote server in a plugin package, so add the server to `config.yaml` and sign in once:

1. Install and enable the plugin (skill and server settings):

   ```bash
   hermes plugins install plunko
   hermes plugins enable plunko
   ```

2. Add the server to `~/.hermes/config.yaml`:

   ```yaml
   mcp_servers:
     plunko:
       url: https://plunko.no/api/mcp
       auth: oauth
       trust: untrusted
   ```

3. Sign in:

   ```bash
   hermes mcp login plunko
   ```

   A browser opens to Plunko's consent page. Without this step every tool call returns 401.

## What is in this repository

| Path | What |
| --- | --- |
| `mcp.json`, `plugin.json` | Agent Plugins v1 package (Hermes, Cursor) |
| `.cursor-plugin/` | Cursor Marketplace and Grok Bot |
| `.claude-plugin/` | Claude Code marketplace (the plugin is in `claude/`) |
| `claude/` | Claude plugin, as listed in the Claude directory |
| `.grok-plugin/` | Grok Build plugin and marketplace |
| `gemini-extension.json` | Gemini CLI extension |
| `skills/plunko/` | What Plunko does and three prompts to try |

This repository has no code that runs on your machine. The plugin sends every tool call to Plunko's hosted server at `https://plunko.no/api/mcp`.

## What the plugin does on your machine and network

- The plugin has no local code and no background processes. Its tool calls go over HTTPS to `https://plunko.no/api/mcp`.
- If the MCP server is not connected and your agent can run shell commands, the skill tells it to use the [`plunko`](https://www.npmjs.com/package/plunko) command line tool through `npx`. That downloads the package from npm and calls `https://plunko.no`. Its sign-in is stored in `~/.config/plunko/config.json`, readable only by you.
- Sign-in is OAuth in the browser (in Hermes, after `hermes mcp login plunko`). Your agent stores the access and refresh token the way it stores any MCP sign-in; the plugin never reads tokens or files itself.
- Write tools create tables, add rows and save signals in your Plunko workspace. No tool deletes anything.
- Enrichment uses credits from your Plunko workspace. `foresla_berikelse` shows the cost first, and `bekreft` only runs with the one-time code from that proposal.
- In Hermes the server is marked `untrusted`, so Hermes asks before each tool call until you choose to allow it.
- No telemetry beyond the requests the tools make.

## Sign-in

OAuth 2.1 with PKCE. Claude, ChatGPT, Cursor, Grok and Gemini CLI open a browser to sign in the first time the agent calls Plunko. Hermes needs the login step above (`hermes mcp login plunko`). On the consent page you choose what the agent may do: read (always on), write and enrich. Nothing is ever deleted. Remove the connection under Settings → Connected apps in Plunko.

## Links

- Documentation: https://plunko.no/integrasjoner/api
- Privacy: https://plunko.no/personvern
- Terms: https://plunko.no/vilkar
- Support: https://plunko.no/kontakt

## License

MIT
