# Hermes Agent — Bao Studio MCP

Get a key first: https://ai.baobaooo.com → **API của tôi** → **Tạo API key** (use your own key).

Add the remote server in a terminal:

```bash
hermes mcp add bao-studio --url https://mcp.baobaooo.com/mcp-relay
```

When Hermes asks for authentication, enter your own Bao Studio API key; Hermes stores the token in `~/.hermes/.env`, not directly in the config file.

Manual alternative — token in `~/.hermes/.env` as `BAO_STUDIO_MCP_TOKEN`, referenced from `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  bao-studio:
    url: https://mcp.baobaooo.com/mcp-relay
    headers:
      Authorization: "Bearer ${BAO_STUDIO_MCP_TOKEN}"
```

Verify: restart Hermes / reopen the session, confirm `bao-studio` tools are listed, then ask it to *"list Bao Studio models and pricing"* (`list_models` / `get_pricing` — read-only). Check `estimate_cost` / `check_balance` before any paid generation.

Source: tab **MCP & Connectors** in Bao Studio.
