# AGENTS.md

Instructions for AI coding agents that work in this repository.

## What this repository is

This repository holds the manifests that list the hosted Algomo MCP server in MCP clients and directories. It has no server code. The server runs at `https://mcp.algomo.com/mcp` (Streamable HTTP, OAuth 2.1 sign-in, no API key), and its code and deploys are in a different repository. Do not add server code, build steps or dependencies here.

To use Algomo from an agent (not to edit this repository), read [llms-install.md](llms-install.md), [skills/algomo/SKILL.md](skills/algomo/SKILL.md) or https://www.algomo.com/agents.md.

## Files

| File | Read by |
|---|---|
| `server.json` | The official MCP Registry (`io.github.algomo/algomo`) |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code plugin and marketplace |
| `.cursor-plugin/plugin.json`, `mcp.json` | Cursor and Grok Build |
| `gemini-extension.json` | Gemini CLI |
| `rakazo/plugin.json`, `rakazo/mcp.json` | Agent Plugins format (agent-plugins.org), for Rakazo |
| `skills/algomo/SKILL.md` | Skill-based agents |
| `llms-install.md` | Install steps for coding agents such as Cline |
| `glama.json` | Glama listing |
| `assets/logo-400.png`, `.claude-plugin/icon.png` | Directory icons |

## Rules

1. Every manifest points at the same server URL: `https://mcp.algomo.com/mcp`. If you change it in one file, change it in all of them.
2. Keep each manifest in the format of the client that reads it. Do not add fields from one format to another. For example, the Claude plugin manifest and the Agent Plugins manifest have different schemas.
3. A push to `main` that changes `server.json` publishes to the MCP Registry (`.github/workflows/publish.yml`). Increase `version` in `server.json` for every change, because the registry refuses a version that it already has.
4. Keep the tool list the same as the live server: `algomo_read`, `algomo_edit`, `algomo_publish`, `algomo_run`. The live `tools/list` is the source of truth.
5. Algomo has no public REST API. Do not describe one, and do not write "open API". The MCP server and workflow webhooks are the programmatic surface.
6. Do not name the third-party vendor behind Algomo's app integrations. Write "a connected app and a workflow".
7. Do not use em dashes in text.
8. Do not put secrets, tokens or personal data in any file. The server uses OAuth, so no file needs a key.

## Check your change

- Each JSON file must parse: `for f in $(git ls-files '*.json'); do python3 -m json.tool "$f" >/dev/null || echo "$f"; done`
- The server URL must be the same in every file: `git grep -n "mcp.algomo.com"`
