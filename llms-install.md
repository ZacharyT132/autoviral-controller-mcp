# Installing the AutoViral Controller MCP (for AI agents such as Cline)

This is a hosted, remote MCP server. There is nothing to clone, build or run.

1. Add a remote MCP server with:
   - **Name:** `autoviral-controller`
   - **URL:** `https://avirality.com/api/mcp/controller`
   - **Transport:** Streamable HTTP
2. Connect. The server answers `401` with OAuth metadata, so the client opens a browser: the user signs in to AutoViral and presses **Allow**. No API key is needed.
3. If the client cannot do OAuth, ask the user for an AutoViral API key (dashboard: Settings → Developer → Use an API key instead) and send it as the header `Authorization: Bearer <key>`.

Cline `cline_mcp_settings.json` entry:

```json
{
  "mcpServers": {
    "autoviral-controller": {
      "type": "streamableHttp",
      "url": "https://avirality.com/api/mcp/controller"
    }
  }
}
```

The user needs an AutoViral Controller plugged into their iPhone and the AVScreenStream app running on it (https://avirality.com/controller/). Start with the `phones` tool, then `screen`.
