# Kiro2Chat

**[English](README.md)** | **[中文](docs/README_CN.md)**

**Run Kiro on your own server and work with it from your phone.** Kiro2Chat connects `kiro-cli` to Telegram, Lark/Feishu, Discord and the browser. Ask it to investigate a problem, change code or run a command; when Kiro needs permission, you approve it in the chat.

It talks to Kiro through the **[Agent Client Protocol (ACP)](https://kiro.dev/docs/cli/acp/), the interface Kiro officially supports** for connecting other clients. It has been built on ACP since March 2026; [Kiro Crew](https://kiro.dev/changelog/crew/0-1/), the open-source personal agent Kiro released in August 2026, drives `kiro-cli` over the same protocol.

| Approve before it acts | Ask from Lark / Feishu |
|:---:|:---:|
| <img src="docs/screenshots/webui-chatbox.png" width="501" alt="Web chat: Kiro asks for permission to fetch a page, with Allow, Trust and Deny buttons"> | <img src="docs/screenshots/lark-chat.png" width="274" alt="Lark: Kiro answers a question with steps, links and a highlighted code block"> |

## When it helps

- **You are away from your desk.** Check logs, restart a service or make a small fix from your phone, and pick up a Kiro session you started on the server.
- **You want regular checks.** Schedule a prompt, such as "has AWS patched this CVE yet?", and get the answer in your chat.
- **You want to build on Kiro CLI.** The code is a small, working example of a custom ACP client: session handling, streaming, tool calls and permission requests, with four chat adapters.

## How it works

![Messages go from Telegram, Lark, Discord or the browser to kiro2chat on your server, which drives kiro-cli over the Agent Client Protocol; answers and approval requests come back to the chat](docs/architecture.png)

- **Official interface only.** Kiro2Chat starts `kiro-cli acp` and exchanges JSON-RPC messages with it over stdio. Sign-in, models, tools and billing stay with Kiro CLI; Kiro2Chat never reads Kiro credentials or calls Kiro's private APIs.
- **One session per workspace.** Chats that use the same workspace share one Kiro session, so you can start in Telegram and continue in the browser. Each prompt carries a `[platform/user]` tag.
- **Approvals go to the chat that asked.** Allow once, trust or deny. No reply within 1 to 3 minutes, depending on the platform, counts as a denial.
- **No public endpoint needed.** The Telegram, Lark and Discord bots all connect outwards.

## Features

| Area | What you get |
|---|---|
| **Chat** | Streaming replies, tool-call display and image input on Telegram, Lark/Feishu, Discord and the built-in web chat |
| **Workspaces** | Several project directories, switched with `/workspace`, or one fixed for all chats |
| **Sessions** | Browse every `kiro-cli` session on the server by directory, delete in batches, or continue one from chat |
| **Scheduled tasks** | Run a prompt at an interval or on a cron schedule and send the answer to any chat |
| **Agents and models** | Switch with `/agent` and `/model` |
| **Access control** | Allowlist per platform, bound with a one-time `/claim` token; optional Cognito sign-in for the web console |
| **Operations** | Web admin console, systemd user service, one-click `upgrade.sh`, `kiro-cli` started on demand and stopped when idle |

<details>
<summary>More screenshots: admin console, sessions, scheduled tasks, settings, Telegram</summary>

| Admin console | Sessions |
|:---:|:---:|
| <img src="docs/screenshots/webui-dashboard.png" width="380" alt="Dashboard with the status of each chat adapter"> | <img src="docs/screenshots/webui-sessions.png" width="380" alt="Sessions grouped by workspace directory"> |
| **Scheduled tasks** | **Adapter settings** |
| <img src="docs/screenshots/webui-settings-heartbeat.png" width="380" alt="Scheduled tasks with interval, workspace, target and prompt"> | <img src="docs/screenshots/webui-settings-adapter.png" width="380" alt="Credentials and authorization per chat adapter"> |
| **Telegram: run a command** | **Telegram: switch models** |
| <img src="docs/screenshots/kiro-tgbot-2.png" width="240" alt="Kiro restarts a service with a shell command and reports the result"> | <img src="docs/screenshots/kiro-tgbot-1.png" width="240" alt="The /model command lists the available models"> |

</details>

## Before you start

- **Kiro2Chat is meant for one person.** Everyone on an allowlist uses the same signed-in `kiro-cli`, with its access to your files and shell. Add only your own accounts.
- **Turn on `Require authorization` for every bot you enable.** It is on by default for Telegram only.
- **Scheduled tasks run unattended.** Their permission requests are approved automatically, so keep those prompts read-only.

## Quick Start

```bash
# Prerequisites: kiro-cli installed and logged in
git clone https://github.com/aleck31/Kiro2Chat.git
cd Kiro2Chat
uv sync

# Run in foreground (dev / debug)
uv run kiro2chat run

# Or deploy as a systemd user service
kiro2chat install             # generate unit file, enable service
kiro2chat start               # start daemon
kiro2chat status              # show status
kiro2chat stop                # stop daemon
```

Open `http://127.0.0.1:7860` for the admin dashboard. Configure tokens at `/settings`.

For platform-specific bot setup (BotFather, Lark/Feishu developer console,
Discord developer portal) and production operation tips, see
[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Commands

All adapters support the following commands:

| Command | Description |
|---------|-------------|
| `/model` | View/switch model |
| `/agent` | View/switch agent mode |
| `/workspace` | List workspaces, marking the active one |
| `/workspace <name>` | Switch to a workspace |
| `/context` | Show context usage |
| `/cancel` | Cancel current operation |
| `/reset` | Reset session |
| `/claim <token>` | Redeem a claim token to join the allowlist |
| `/help` | Show help |

> Discord & Lark: @bot to trigger in group chats, DM for direct conversation.

## Configuration

All configuration is managed via `~/.config/kiro2chat/config.toml`, or through the Web Admin Dashboard at `/settings`.

```toml
[telegram]
bot_token = "your-token"
enabled = true                   # disable to keep creds but not auto-start

[lark]
app_id = "cli_xxx"
app_secret = "xxx"
domain = "feishu"              # feishu | lark
enabled = true

[discord]
bot_token = "your-token"
enabled = true

[web]
host = "127.0.0.1"
port = 7860

[auth]                              # optional: gate the dashboard behind Cognito OIDC
enabled = false
cognito_region = "ap-southeast-1"
cognito_user_pool_id = "ap-southeast-1_xxxxxxxxx"
cognito_client_id = "xxxxxxxxxxxxxxxxxxxxxxxxxx"
cognito_client_secret = "xxx"       # confidential app client secret
cognito_domain = "your-hosted-ui-domain"   # the prefix, not the full URL
base_url = "https://kiro.example.com"       # public URL; redirect_uri = base_url + /auth/callback
# allowed_emails = "a@x.com,b@x.com"        # optional; empty = any pool user

[acp]
kiro_cli_path = "kiro-cli"
workspace_mode = "per_chat"         # per_chat | fixed
fixed_workspace = "default"         # only used when workspace_mode = "fixed"
idle_timeout = 1200                 # seconds before idle session reap; 0 disables
response_timeout = 3600             # max wait per prompt

[workspaces.default]
path = "~/.local/share/kiro2chat/workspaces/default"
# session_id = "..."                # managed by kiro2chat, do not set manually

[workspaces.my-project]
path = "~/repos/my-project"
```

### Session sharing

Sessions are keyed by **workspace**, not chat_id. Messages sent via Telegram, Lark,
Discord, or Web that all target the same workspace land in the same kiro session —
giving cross-platform context continuity. Each prompt is tagged with `[platform/user]`
so kiro can tell messages apart.

## Project Structure

```
upgrade.sh              # One-click upgrade: git pull + uv sync + restart
src/
├── app.py              # Entry point, CLI
├── config.py           # Configuration (dataclass with field factories)
├── config_manager.py   # TOML config read/write
├── log_context.py      # Logging context
├── manager.py          # Adapter lifecycle manager
├── server.py           # WebServer — hosts NiceGUI, assembles pages, boots manager
├── acp/
│   ├── client.py       # ACP JSON-RPC client (kiro-cli subprocess)
│   ├── bridge.py       # Per-workspace session sharing, permission routing
│   └── session_store.py# Read kiro-cli on-disk sessions; delete via kiro-cli
├── adapters/
│   ├── base.py         # Adapter interface + shared /command dispatcher
│   ├── telegram.py     # Telegram adapter (aiogram)
│   ├── lark.py         # Lark/Feishu adapter (lark-oapi WebSocket)
│   ├── discord.py      # Discord adapter (discord.py)
│   └── web.py          # Web Chat adapter — send/receive, permission card
└── webui/
    ├── layout.py       # Shared top-nav page shell
    ├── dashboard.py    # /  — adapter status, active sessions, live stats
    ├── sessions.py     # /sessions — on-disk session browser (group/delete/adopt)
    ├── settings.py     # /settings — tabbed config (ACP / Workspaces / Adapters)
    ├── chat.py         # /chat — chat page layout + rendering helpers
    └── auth.py         # Cognito OIDC login + gating middleware (optional)
```

## Tech Stack

| Component | Technology |
|-----------|------------|
| ACP Transport | JSON-RPC 2.0 over stdio |
| Web UI (Chat + Admin) | NiceGUI |
| Telegram Bot | aiogram 3 |
| Lark/Feishu Bot | lark-oapi (WebSocket) |
| Discord Bot | discord.py 2 |
| Config | TOML (config.toml) |
| Package Manager | uv + hatchling |
| Python | ≥ 3.13 |

## Related

- [open-kiro](https://github.com/aleck31/open-kiro) — OpenAI-compatible API gateway for Kiro (the API proxy counterpart)

## License

MIT

---

Author: [aleckx](https://aleckx.people.aws.dev/)
