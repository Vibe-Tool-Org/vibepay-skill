# Installing vibepay in Cline

This is a hosted (remote) MCP server over streamable HTTP. There is nothing to download or build.

1. Ask the user for their API key for this service (from their account dashboard). Never invent one, and do not print it back.
2. Add this entry to Cline's `cline_mcp_settings.json`, replacing `YOUR_API_KEY`:

```json
{
  "mcpServers": {
    "vibepay": {
      "type": "streamableHttp",
      "url": "https://payment.vibetool.org/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      },
      "disabled": false
    }
  }
}
```

3. Verify: the server should appear as connected and list its tools. A 401 answer means the key is missing or wrong.

Server URL: https://payment.vibetool.org/mcp
