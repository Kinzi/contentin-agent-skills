# Claude Desktop: OAuth (mcp-remote bridge)

Only for setups that cannot use Settings, Connectors. Merge this into `claude_desktop_config.json`; the bridge opens the ContentIn sign-in page on first use.

```json
{
  "mcpServers": {
    "contentin": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote@0.16.5",
        "https://mcp.contentin.io/mcp-server",
        "--transport",
        "http-only"
      ]
    }
  }
}
```
