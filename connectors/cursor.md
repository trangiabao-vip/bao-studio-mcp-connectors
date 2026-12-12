# Cursor — Bao Studio MCP

Get a key first: https://ai.baobaooo.com → **API của tôi** → **Tạo API key** (use your own key below).

In Cursor: **Settings → Features → MCP Servers → Add New**, then enter:

- URL: `https://mcp.baobaooo.com/mcp-relay`
- Header: `Authorization: Bearer {API_KEY}`
- Server name: `bao-studio`

(Equivalently, add the same entry to Cursor's MCP JSON config: `{"mcpServers": {"bao-studio": {"url": "https://mcp.baobaooo.com/mcp-relay", "headers": {"Authorization": "Bearer {API_KEY}"}}}}`.)

Verify: the server shows connected with tools such as `list_models` / `get_pricing`; ask Cursor to *"list Bao Studio models and pricing"* before any paid job.

Troubleshooting: if Cursor reports unauthorized, the header name/value must match exactly — key from **API của tôi**, no extra quotes. Source: tab **MCP & Connectors** in Bao Studio.
