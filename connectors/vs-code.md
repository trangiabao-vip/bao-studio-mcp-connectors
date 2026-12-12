# VS Code — Bao Studio MCP

Get a key first: https://ai.baobaooo.com → **API của tôi** → **Tạo API key** (use your own key below).

Per the Bao Studio tab **MCP & Connectors**, VS Code uses its `settings.json`: add server `bao-studio` with the shared URL and header:

```json
{
  "mcpServers": {
    "bao-studio": {
      "url": "https://mcp.baobaooo.com/mcp-relay",
      "headers": { "Authorization": "Bearer {API_KEY}" }
    }
  }
}
```

Verify: reload VS Code, confirm `bao-studio` is connected and its tools (e.g. `list_models`, `get_pricing`) are listed, then ask the agent to *"list Bao Studio models and pricing"* — read-only, no charge.

Troubleshooting: 401 = header must be exactly `Bearer {API_KEY}` with your current key; create a fresh key in **API của tôi** if yours was revoked. Source: tab **MCP & Connectors** in Bao Studio (VS Code is documented there as `settings.json`).
