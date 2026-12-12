# Claude Code — Bao Studio MCP

Get a key first: https://ai.baobaooo.com → **API của tôi** → **Tạo API key** (use your own key below).

```bash
claude mcp add --transport http --scope user bao-studio https://mcp.baobaooo.com/mcp-relay --header "Authorization: Bearer {API_KEY}"
```

Verify: restart Claude Code, check `bao-studio` in your MCP list, then ask it to *"list Bao Studio models and pricing"* (`list_models` / `get_pricing` — read-only). Check `estimate_cost` / `check_balance` before any paid generation.

Troubleshooting: if the server never appears, re-run the command and confirm there are no spaces in the header value; 401 = wrong/revoked key — create a new one in **API của tôi**. Source: tab **MCP & Connectors** in Bao Studio.
