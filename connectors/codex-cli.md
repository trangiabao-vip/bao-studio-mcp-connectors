# Codex CLI — Bao Studio MCP

Get a key first: https://ai.baobaooo.com → **API của tôi** → **Tạo API key** (use your own key below).

Add to `~/.codex/config.json`:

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

Verify: start a new Codex CLI session, confirm `bao-studio` tools are listed, then ask it to *"list Bao Studio models and pricing"* (`list_models` / `get_pricing` — read-only). Use `estimate_cost` / `check_balance` before spending.

Troubleshooting: config is read at session start — restart the CLI after editing. 401 = wrong/revoked key. Source: tab **MCP & Connectors** in Bao Studio. Never commit the file with a real key in it.
