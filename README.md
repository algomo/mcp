# Algomo MCP server

Set up and run [Algomo](https://www.algomo.com/?utm_source=github&utm_medium=referral&utm_campaign=mcp_readme)'s AI customer service and sales agent from your AI assistant.

Algomo is a self-integrating AI customer service and sales agent. It connects to 1,900+ apps, answers from your live systems, and works on website chat, WhatsApp, Instagram, email and more.

With the MCP server, your assistant can:

- read your workspace: chatbots, workflows, custom agents, cards, knowledge-base pages, connectors, conversations and past workflow runs
- create, change and delete configuration: knowledge, greetings, workflows, integrations and the website messenger. These changes are staged in an edit session and go live when the session is published.
- change messenger settings, tasks and onboarding answers, which take effect immediately
- publish an edit session, making its changes live, or discard it, and write data table rows live
- run workflows and custom agents, which may send emails or messages as the workflow defines, and send test messages to a chatbot
- with the optional Algomo browser extension, test your own website: on the websites listed in your Algomo workspace, and only in tabs you turned the extension on for, it loads pages, runs scripts in them and sends requests to the site as your signed-in browser, to learn how the site works and to try the chatbot there. It does nothing on any other site.

## Connect

- **Server URL:** `https://mcp.algomo.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth. You sign in with your Algomo account. No API key needed.

Add the URL as a custom connector or remote MCP server in Claude, ChatGPT, Cursor or any MCP client. Step-by-step guide: https://www.algomo.com/docs/mcp/connect?utm_source=github&utm_medium=referral&utm_campaign=mcp_readme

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

The manifests and the skill in this repository only add the remote server `https://mcp.algomo.com/mcp` to your client, with usage instructions. They run no code on your machine. All requests go to Algomo's server, and only after you sign in with your Algomo account. The server acts with the permissions of your account.

## Tools

| Tool | What it does |
|---|---|
| `algomo_read` | Reads your workspace. |
| `algomo_edit` | Creates, changes and deletes configuration in an edit session, and changes messenger settings, tasks and onboarding answers directly. |
| `algomo_publish` | Makes a session's changes live, or discards them, and writes data table rows live. Your client asks you first. |
| `algomo_run` | Runs workflows, custom agents, test replies and test cases, and tests your website through the browser extension, only on the websites listed in your workspace. Your client asks you first. |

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
- `.claude-plugin/marketplace.json`: Claude Code marketplace manifest
- `plugins/algomo/`: the Claude Code plugin (manifest, MCP server configuration, its own copy of the skill and its directory listing README)
- `.cursor-plugin/plugin.json` and `mcp.json`: Cursor and Grok Build plugin manifest
- `gemini-extension.json`: Gemini CLI extension manifest
- `skills/algomo/SKILL.md`: agent skill
- `llms-install.md`: install steps for AI coding agents such as Cline
- `glama.json`: Glama listing metadata

The server itself is hosted by Algomo.

## Contributing

- Every manifest points at the same server URL, `https://mcp.algomo.com/mcp`. Change it in all of them or none.
- Each manifest keeps the format of the client that reads it.
- A push to `main` that changes `server.json` publishes to the MCP Registry, so every change to it raises its `version`.
- The tool list matches the live server's `tools/list`, in this README, `skills/algomo/SKILL.md` and both files in `plugins/algomo/`.
- `plugins/algomo/` is what the Claude plugin directory checks. Its text holds no commands, file names or setup steps; those live in this README.
- No file holds secrets, tokens or personal data. The server uses OAuth.

## License

MIT
