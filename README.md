# Bao Studio MCP for your AI agent — Kiro · Claude Code · Cursor · Codex CLI · VS Code · Antigravity · Hermes Agent · OpenClaw · Claude Desktop

Connect your AI coding agent to Bao Studio video/image generation over MCP (Streamable HTTP), then **check the price before you spend anything**.

- Server (same for every app): `https://mcp.baobaooo.com/mcp-relay`
- Health check: `https://mcp.baobaooo.com/health` → `{"ok":true,"service":"bao-studio-mcp","version":"1.0.0"}` (verified 200, 2026-12-12)
- Tools exposed: 22 — including `list_models`, `get_model_schema`, `get_pricing`, `estimate_cost`, `check_balance`, `create_generation`, `get_job_status`, `get_job_output_url`, `text_to_image`, `text_to_video`, `image_to_video`, `audio_to_video`, `inpaint_video_mask`, motion/depth/canny transfer, and more.
- Billing model: pay-per-job. Always ask your agent to call `get_pricing` / `estimate_cost` and `check_balance` first — never guess the price.

## Get your API key (once, ~1 minute)

1. Register / sign in at **https://ai.baobaooo.com**
2. Open the **API của tôi** tab → **Tạo API key**
3. Copy your key. It is used as the header `Authorization: Bearer {API_KEY}` in every app below — `{API_KEY}` here is always *your own* key.

Security: never commit a real key to git, never share it, never paste it into a public config sample. One key per person/machine.

## Pick your app

| App | Guide |
|---|---|
| Kiro | [connectors/kiro.md](connectors/kiro.md) — one-click install or `~/.kiro/settings/mcp.json` |
| Claude Code | [connectors/claude-code.md](connectors/claude-code.md) — `claude mcp add` over HTTP |
| Claude Desktop | [connectors/claude-desktop.md](connectors/claude-desktop.md) — `claude_desktop_config.json` |
| Cursor | [connectors/cursor.md](connectors/cursor.md) — Settings → Features → MCP Servers |
| Codex CLI | [connectors/codex-cli.md](connectors/codex-cli.md) — `~/.codex/config.json` |
| VS Code | [connectors/vs-code.md](connectors/vs-code.md) — `settings.json` |
| Antigravity | [connectors/antigravity.md](connectors/antigravity.md) — JSON config like Kiro |
| Hermes Agent | [connectors/hermes-agent.md](connectors/hermes-agent.md) — `hermes mcp add`, token in `~/.hermes/.env` |
| OpenClaw | [connectors/openclaw.md](connectors/openclaw.md) — Settings → MCP, Streamable HTTP + `openclaw mcp doctor` |

Official in-product source: tab **MCP & Connectors** inside Bao Studio at https://ai.baobaooo.com — if anything here and that tab ever disagree, trust the tab.

## Verify it works (no paid job needed)

1. Restart the app after saving the config.
2. Open its MCP server list — `bao-studio` should show connected with its tools (e.g. `list_models`, `get_pricing`).
3. Ask the agent: *"Use Bao Studio MCP to list the models and pricing"* — this calls read-only tools only. Only ask for a generation when you intend to pay for that job.

## Troubleshooting

- **401 / unauthorized:** the header must be exactly `Authorization: Bearer {API_KEY}` with *your* key, no quotes inside the JSON value, no trailing spaces. If the key was revoked, create a new one in **API của tôi**.
- **Server not listed after saving:** restart the app fully (quit, not just close the window), then re-open the MCP list.
- **Tools listed but generation fails on balance/price:** call `check_balance` and `estimate_cost` in the agent first; top up / adjust parameters before retrying — do not loop paid attempts blindly.
- **Wrong URL typos:** the host is `mcp.baobaooo.com`, path is `/mcp-relay`, scheme `https`. Test `https://mcp.baobaooo.com/health` in a browser first.
- **Key leaked into a config you committed:** revoke it in **API của tôi** and create a new key elsewhere (env / secret store), never in the committed file.

## Tiếng Việt — dùng thử

Cài Bao Studio MCP vào Kiro, Claude Code, Claude Desktop, Cursor, Codex CLI, VS Code, Antigravity, Hermes Agent hoặc OpenClaw bằng URL `https://mcp.baobaooo.com/mcp-relay` + API key của bạn → agent gọi được 22 công cụ tạo/chỉnh video & ảnh, xem giá bằng `get_pricing` trước khi tốn phí.

👉 Đăng ký lấy API key: https://ai.baobaooo.com (đăng nhập → tab **API của tôi** → **Tạo API key**)
📖 Cấu hình từng app: thư mục `connectors/` trong repo này hoặc tab **MCP & Connectors** trong Bao Studio.

---
*Bao Studio MCP — an MCP gateway for external AI agents to generate & edit video/image. This repo is documentation only; it contains no API keys and no production code.*
