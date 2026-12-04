# Plunko for AI agents

Plunko covers every company in Norway, with roles, annual accounts and events such as new CEOs, address changes and bankruptcies. This plugin connects your agent to Plunko's hosted MCP server, so it can:

- search Norwegian companies by industry, municipality, size and events
- look up one company by organisation number
- save a search as a table in your Plunko workspace, and add rows to it
- follow signals for the companies you care about
- enrich table rows with company data, after you confirm the cost

Requires a Plunko account ([plunko.no](https://plunko.no)). Answers are in Norwegian.

## Install

The plugin contains the MCP server and one skill:

| Path | What |
| --- | --- |
| `mcp.json` | The hosted MCP server, `https://plunko.no/api/mcp` (streamable HTTP) |
| `skills/plunko/` | What Plunko does and three prompts to try |
| `.cursor-plugin/plugin.json` | Manifest for the Cursor Marketplace and Grok Bot |

Any MCP client can use the server directly:

```json
{
  "mcpServers": {
    "plunko": { "url": "https://plunko.no/api/mcp" }
  }
}
```

## Sign-in

OAuth 2.1 with PKCE. The first time the agent calls Plunko, a browser opens to sign in. On the consent page you choose what the agent may do: read (always on), write and enrich. Nothing is ever deleted. Remove the connection under Settings → Connected apps in Plunko.

## Links

- Documentation: https://plunko.no/integrasjoner/api
- Privacy: https://plunko.no/personvern
- Terms: https://plunko.no/vilkar
- Support: https://plunko.no/kontakt

## License

MIT
