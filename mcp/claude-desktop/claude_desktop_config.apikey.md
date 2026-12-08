# Claude Desktop: API key (mcp-remote bridge)

Only for setups that cannot use Settings, Connectors. Merge this into `claude_desktop_config.json` and replace `PASTE_YOUR_CONTENTIN_KEY` with a key from app.contentin.io, Profiles, Connections.

```json
{
  "mcpServers": {
    "contentin": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote@0.16.5",
        "https://mcp.contentin.io/mcp-server",
        "--header",
        "X-MCP-Key:PASTE_YOUR_CONTENTIN_KEY",
        "--transport",
        "http-only"
      ]
    }
  }
}
```
