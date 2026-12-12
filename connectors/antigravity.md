# Antigravity — Bao Studio MCP

Get a key first: https://ai.baobaooo.com → **API của tôi** → **Tạo API key** (use your own key below).

Per the Bao Studio tab **MCP & Connectors**, Antigravity uses a JSON config like Kiro's — add entry `bao-studio` with the shared URL and header (same JSON shape as the Kiro manual config):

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

Verify: restart Antigravity, confirm `bao-studio` tools appear, then ask it to *"list Bao Studio models and pricing"* (`list_models` / `get_pricing` — read-only, no charge).

Troubleshooting: 401 = check the header value/key; missing server after saving = restart the app. Source: tab **MCP & Connectors** in Bao Studio (Antigravity documented there as JSON config like Kiro).
