# Install the Algomo MCP server

The Algomo MCP server is a hosted remote server. There is nothing to download or build.

1. Add a remote MCP server with this configuration:

```json
{
  "mcpServers": {
    "algomo": {
      "type": "streamableHttp",
      "url": "https://mcp.algomo.com/mcp"
    }
  }
}
```

2. Connect to the server. The client opens a browser window.
3. The user signs in with their Algomo account and approves access. The server uses OAuth 2.1 with PKCE and dynamic client registration. No API key is necessary.
4. Call the `algomo_read` tool with `{ "op": "info:me" }` to confirm the connection.

If the user has no Algomo account, they can sign up at https://www.algomo.com.

Full guide for each client: https://www.algomo.com/docs/mcp/connect
