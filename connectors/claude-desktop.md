# Claude Desktop — Bao Studio MCP

Get a key first: https://ai.baobaooo.com → **API của tôi** → **Tạo API key** (use your own key below).

Add to `claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`):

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

Verify: fully quit and reopen Claude Desktop, confirm `bao-studio` tools appear, then ask it to *"list Bao Studio models and pricing"* (`list_models` / `get_pricing` — read-only, no charge).

Troubleshooting: Claude Desktop reads this file at launch only — saving while it is running shows nothing until restart. 401 = check the header/key. Source: tab **MCP & Connectors** in Bao Studio.
