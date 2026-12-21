# Plunko for Claude

Plunko covers every company in Norway, with roles, annual accounts and events such as new CEOs, address changes and bankruptcies. The data comes from many sources: public registers, the companies' own websites and more. This plugin connects Claude to Plunko's hosted MCP server, so it can:

- search Norwegian companies by industry, municipality, size and events
- look up one company by organisation number
- save a search as a table in your Plunko workspace, and add rows to it
- follow signals for the companies you care about
- enrich table rows with company data, after you confirm the cost

Requires a Plunko account ([plunko.no](https://plunko.no)). Answers are in Norwegian.

## Install

In Claude Code: `/plugin install plunko --marketplace Codehagen/plunko-agent`. The first time a tool runs, your browser opens Plunko's sign-in (OAuth 2.1 with PKCE). On the consent page you choose what Claude may do: read (always on), write and enrich.

## What it can change

Most tools only read. These change something in your Plunko workspace, and Claude asks before each one:

| Tool | What it does |
| --- | --- |
| `lag_tabell_fra_sok` | Saves a search as a new table. |
| `legg_til_rader` | Adds companies to a table. |
| `lagre_signal` | Saves a signal, so Plunko follows those events for you. |
| `foresla_berikelse` | Shows what enriching a table would cost in credits. Nothing runs yet. |
| `bekreft` | Runs the enrichment, only with the one-time code from `foresla_berikelse`, after you say yes to the cost. |

No tool deletes anything, sends email or changes who has access.

## On your machine and network

There is no local code, no shell commands and no background processes. Every tool call goes over HTTPS to `https://plunko.no/api/mcp`. Claude stores the sign-in the way it stores any MCP sign-in; the plugin never reads tokens or files itself. No telemetry beyond the requests the tools make.

To disconnect, go to Settings → Connected apps in Plunko.

## Links

- Documentation: https://plunko.no/integrasjoner/claude
- Privacy: https://plunko.no/personvern
- Terms: https://plunko.no/vilkar
- Support: hei@plunko.no
