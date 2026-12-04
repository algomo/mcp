# Algomo MCP server

Set up and run [Algomo](https://www.algomo.com)'s AI customer service and sales agent from your AI assistant.

Algomo is a self-integrating AI customer service and sales agent. It connects to 1,900+ apps, answers from your live systems, and works on website chat, WhatsApp, Instagram, email and more.

With the MCP server, your assistant can configure the agent: its knowledge, greetings, workflows, integrations and website messenger. It can also test replies and publish changes.

## Connect

- **Server URL:** `https://mcp.algomo.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth. You sign in with your Algomo account. No API key needed.

Add the URL as a custom connector or remote MCP server in Claude, ChatGPT, Cursor or any MCP client. Step-by-step guide: https://www.algomo.com/docs/mcp/connect

### Claude Code

```
/plugin install algomo --marketplace algomo/mcp
```

The plugin adds the Algomo MCP server and the `algomo` skill. Run `/mcp` and sign in to Algomo when Claude Code asks.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=algomo&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.algomo.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

### Gemini CLI

```
gemini extensions install https://github.com/algomo/mcp
```

### Agent skill (OpenClaw, Hermes and other skill-based agents)

The skill is in [`skills/algomo/SKILL.md`](skills/algomo/SKILL.md). It tells the agent how to connect to the server and how to use its tools.

## What the plugin does

The plugin and the extension only add the remote server `https://mcp.algomo.com/mcp` to your client, plus a skill with usage instructions. They run no local code. All requests go to Algomo's server, and only after you sign in with your Algomo account. The server acts with the permissions of your account.

## Tools

| Tool | What it does |
|---|---|
| `algomo_read` | Reads your workspace. It never changes data. |
| `algomo_edit` | Stages configuration changes in an edit session. |
| `algomo_publish` | Makes a session live, or discards it. Your client asks you first. |
| `algomo_run` | Runs workflows, custom agents and test replies. |

## Glama listing

[![Algomo MCP server](https://glama.ai/mcp/servers/algomo/mcp/badges/score.svg)](https://glama.ai/mcp/servers/algomo/mcp)

The Algomo MCP server is listed on Glama: https://glama.ai/mcp/servers/algomo/mcp. On that page you can:

- browse the server's tools and check its quality score
- test the server online with the [MCP Inspector](https://glama.ai/mcp/inspector)

## Privacy and support

- Privacy policy: https://www.algomo.com/privacy-policy
- Support: https://www.algomo.com/contact-us

## Files in this repository

- `server.json`: entry in the [MCP Registry](https://registry.modelcontextprotocol.io) (`io.github.algomo/algomo`)
- `.claude-plugin/`: Claude Code plugin and marketplace manifests
- `.mcp.json`: MCP server configuration for the plugin
- `.cursor-plugin/plugin.json` and `mcp.json`: Cursor and Grok Build plugin manifest
- `gemini-extension.json`: Gemini CLI extension manifest
- `skills/algomo/SKILL.md`: agent skill
- `llms-install.md`: install steps for AI coding agents such as Cline
- `assets/`: 400x400 logo for directories
- `AGENTS.md`: instructions for AI coding agents that edit this repository
- `glama.json`: Glama listing metadata

The server itself is hosted by Algomo.

## License

MIT
