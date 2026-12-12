# OpenClaw — Bao Studio MCP

Get a key first: https://ai.baobaooo.com → **API của tôi** → **Tạo API key** (use your own key).

In the Control UI → **Settings → MCP**, add a server with transport **Streamable HTTP**:

- Name: `bao-studio`
- URL: `https://mcp.baobaooo.com/mcp-relay`
- Header: `Authorization: Bearer {API_KEY}`

Set that header in the Gateway's secret store / env — never put a real token into a file you share or commit.

CLI alternative (then set the header in the editor):

```bash
openclaw mcp add bao-studio --url https://mcp.baobaooo.com/mcp-relay --transport streamable-http
openclaw mcp doctor bao-studio --probe
```

Verify: `bao-studio` connects and lists tools such as `list_models` / `get_pricing`; ask OpenClaw to *"list Bao Studio models and pricing"* before any paid job.

Source: tab **MCP & Connectors** in Bao Studio.
