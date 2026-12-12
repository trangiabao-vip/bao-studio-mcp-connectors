# Kiro — Bao Studio MCP

Server name: `bao-studio` · URL: `https://mcp.baobaooo.com/mcp-relay` · Header: `Authorization: Bearer {API_KEY}` (your own key from https://ai.baobaooo.com → **API của tôi** → **Tạo API key**).

## One-click

```
kiro://mcp/install?url=https://mcp.baobaooo.com/mcp-relay&name=bao-studio&header=Authorization:Bearer {API_KEY}
```

## Manual — `~/.kiro/settings/mcp.json`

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

Verify: restart Kiro, confirm `bao-studio` is connected, then ask it to *"list Bao Studio models and pricing"* (`list_models` / `get_pricing` — read-only, no charge).

Troubleshooting: 401 usually means the header value is not exactly `Bearer {API_KEY}` with your current key. Source: tab **MCP & Connectors** in Bao Studio.
