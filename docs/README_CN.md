# Kiro2Chat

**[English](../README.md)** | **[中文](README_CN.md)**

**让 Kiro 在你自己的服务器上运行，用手机就能指挥它。** Kiro2Chat 把 `kiro-cli` 接到飞书、Telegram、Discord 和浏览器。你可以让它查问题、改代码、跑命令；Kiro 需要授权时，你在聊天里点批准。

它通过 **[Agent Client Protocol（ACP）](https://kiro.dev/docs/cli/acp/) 与 Kiro 交互，这是 Kiro 官方支持的接入方式**。Kiro2Chat 从 2026 年 3 月起就基于 ACP；Kiro 官方在 2026 年 8 月开源的个人 Agent [Kiro Crew](https://kiro.dev/changelog/crew/0-1/)，也是用 ACP 调度 `kiro-cli` 的。

| 执行前先批准 | 在飞书里直接问 |
|:---:|:---:|
| <img src="screenshots/webui-chatbox.png" width="501" alt="Web 聊天：Kiro 请求抓取网页的权限，可选允许、信任或拒绝"> | <img src="screenshots/lark-chat.png" width="274" alt="飞书：Kiro 用步骤、链接和高亮代码块回答问题"> |

## 适合什么场景

- **不在电脑前**：用手机查日志、重启服务、改个小问题，也可以接着服务器上已有的 Kiro 会话继续。
- **需要定时检查**：设好一条提示词，例如“AWS 有没有为这个 CVE 发补丁”，到点把结果发到聊天里。
- **想基于 Kiro CLI 做自己的工具**：代码量不大，可以当作自定义 ACP 客户端的参考，包含会话管理、流式输出、工具调用、权限请求和四个聊天平台的接入。

## 工作原理

![消息从 Telegram、飞书、Discord 或浏览器发到服务器上的 kiro2chat，由它通过 Agent Client Protocol 驱动 kiro-cli；回答和授权请求回到聊天里](architecture.png)

- **只用官方接口**：Kiro2Chat 启动 `kiro-cli acp`，通过 stdio 与它交换 JSON-RPC 消息。登录、模型、工具和计费都由 Kiro CLI 负责；Kiro2Chat 不读取 Kiro 的凭证，也不调用 Kiro 的私有 API。
- **每个 workspace 一个会话**：使用同一 workspace 的聊天共用一个 Kiro 会话，可以在 Telegram 里开始，到浏览器里继续。每条提示词都带 `[平台/用户]` 标记。
- **授权请求发回提问的聊天**：可以允许一次、信任或拒绝。1 到 3 分钟内没有回复（各平台不同）就按拒绝处理。
- **不需要公网入口**：Telegram、飞书和 Discord 的 bot 都是主动向外连接。

## 功能

| 类别 | 内容 |
|---|---|
| **聊天** | Telegram、飞书、Discord 和内置 Web 聊天，都支持流式回复、工具调用展示和图片输入 |
| **Workspace** | 可配置多个项目目录，用 `/workspace` 切换，也可以固定为一个 |
| **会话管理** | 按目录浏览服务器上全部 `kiro-cli` 会话，批量删除，或选一个在聊天里继续 |
| **定时任务** | 按间隔或 cron 运行提示词，把结果发到任一聊天 |
| **Agent 和模型** | 用 `/agent`、`/model` 切换 |
| **访问控制** | 每个平台独立白名单，用一次性 `/claim` 令牌绑定账号；Web 控制台可选 Cognito 登录 |
| **运维** | Web 管理控制台、systemd 用户服务、`upgrade.sh` 一键升级；`kiro-cli` 按需启动，空闲时停止 |

<details>
<summary>更多截图：管理控制台、会话管理、定时任务、设置、Telegram</summary>

| 管理控制台 | 会话管理 |
|:---:|:---:|
| <img src="screenshots/webui-dashboard.png" width="380" alt="控制台首页，显示各聊天平台的状态"> | <img src="screenshots/webui-sessions.png" width="380" alt="按 workspace 目录分组的会话列表"> |
| **定时任务** | **聊天平台设置** |
| <img src="screenshots/webui-settings-heartbeat.png" width="380" alt="定时任务：间隔、workspace、目标和提示词"> | <img src="screenshots/webui-settings-adapter.png" width="380" alt="各平台的凭证和白名单设置"> |
| **Telegram：执行命令** | **Telegram：切换模型** |
| <img src="screenshots/kiro-tgbot-2.png" width="240" alt="Kiro 用 shell 命令重启服务并汇报结果"> | <img src="screenshots/kiro-tgbot-1.png" width="240" alt="用 /model 查看可用模型"> |

</details>

## 使用前须知

- **Kiro2Chat 按个人使用设计**：白名单里的账号共用同一个已登录的 `kiro-cli`，也共用它对文件和 shell 的访问权限，请只加自己的账号。
- **启用的每个 bot 都要打开 `Require authorization`**：默认只有 Telegram 是打开的。
- **定时任务无人值守**：它的权限请求会自动批准，提示词请只做只读检查。

## 快速开始

```bash
# 前置条件：kiro-cli 已安装并登录
git clone https://github.com/aleck31/Kiro2Chat.git
cd Kiro2Chat
uv sync

# 前台运行（开发/调试）
uv run kiro2chat run

# 或部署为 systemd user 服务
kiro2chat install             # 生成 unit 文件并启用
kiro2chat start               # 启动
kiro2chat status              # 查看状态
kiro2chat stop                # 停止
```

打开 `http://127.0.0.1:7860` 进入管理面板，在 `/settings` 页面配置 Token。

各平台 bot 的申请步骤（BotFather、飞书开放平台、Discord Developer Portal）
以及生产运维建议，参见 [DEPLOYMENT.md](DEPLOYMENT.md)。

## 命令

所有 adapter 均支持以下命令：

| 命令 | 说明 |
|------|------|
| `/model` | 查看/切换模型 |
| `/agent` | 查看/切换 Agent |
| `/workspace` | 列出所有 workspace（标注当前） |
| `/workspace <name>` | 切换 workspace |
| `/context` | 查看上下文使用率 |
| `/cancel` | 取消当前操作 |
| `/reset` | 重置会话 |
| `/claim <token>` | 使用一次性令牌加入白名单 |
| `/help` | 帮助 |

> Discord 和飞书：群聊中 @bot 触发，私聊直接对话。

## 配置

所有配置通过 `~/.config/kiro2chat/config.toml` 管理，也可通过 Web 管理面板 `/settings` 页面修改。

```toml
[telegram]
bot_token = "your-token"
enabled = true                   # 关闭后保留凭证但不 auto-start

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

[auth]                              # 可选：用 Cognito OIDC 给 dashboard 加登录
enabled = false
cognito_region = "ap-southeast-1"
cognito_user_pool_id = "ap-southeast-1_xxxxxxxxx"
cognito_client_id = "xxxxxxxxxxxxxxxxxxxxxxxxxx"
cognito_client_secret = "xxx"       # confidential app client 的 secret
cognito_domain = "your-hosted-ui-domain"   # 只填前缀，不是完整 URL
base_url = "https://kiro.example.com"       # 对外 URL；redirect_uri = base_url + /auth/callback
# allowed_emails = "a@x.com,b@x.com"        # 可选；留空 = pool 内任意用户

[acp]
kiro_cli_path = "kiro-cli"
workspace_mode = "per_chat"         # per_chat | fixed
fixed_workspace = "default"         # 仅 workspace_mode = "fixed" 时生效
idle_timeout = 1200                 # 空闲 session 回收时间（秒），0 禁用
response_timeout = 3600             # 单次 prompt 最大等待

[workspaces.default]
path = "~/.local/share/kiro2chat/workspaces/default"
# session_id = "..."                # kiro2chat 自动维护，不要手动改

[workspaces.my-project]
path = "~/repos/my-project"
```

### 会话共享

Session 按 **workspace** 作为 key，不是按 chat_id。TG / 飞书 / Discord / Web
只要指向同一个 workspace，就会复用同一个 kiro session —— 实现跨平台上下文一致。
每条消息会被 prepend `[platform/user]` 让 kiro 区分来源。

## 项目结构

```
upgrade.sh              # 一键升级:git pull + uv sync + 重启
src/
├── app.py              # 入口、CLI
├── config.py           # 配置（dataclass + field_factory，支持 reload）
├── config_manager.py   # TOML 配置读写
├── log_context.py      # 日志上下文
├── manager.py          # Adapter 生命周期管理
├── server.py           # WebServer — 承载 NiceGUI，装配页面，启动 manager
├── acp/
│   ├── client.py       # ACP JSON-RPC 客户端
│   ├── bridge.py       # 按 workspace 共享 session、权限路由
│   └── session_store.py# 读取 kiro-cli 磁盘 session；删除走 kiro-cli
├── adapters/
│   ├── base.py         # Adapter 接口 + 共享命令 dispatcher
│   ├── telegram.py     # Telegram Adapter (aiogram)
│   ├── lark.py         # 飞书 Adapter (lark-oapi WebSocket)
│   ├── discord.py      # Discord Adapter (discord.py)
│   └── web.py          # Web Chat Adapter — 收发消息、权限卡片
└── webui/
    ├── layout.py       # 统一顶部导航
    ├── dashboard.py    # / — adapter 状态、session、实时统计
    ├── sessions.py     # /sessions — 磁盘 session 浏览器（分组/删除/收编）
    ├── settings.py     # /settings — tab 式配置（ACP / Workspaces / Adapters）
    ├── chat.py         # /chat — 聊天页面 + 渲染 helpers
    └── auth.py         # Cognito OIDC 登录 + 鉴权中间件（可选）
```

## 技术栈

| 组件 | 技术 |
|------|------|
| ACP 传输 | JSON-RPC 2.0 over stdio |
| Web UI (Chat + Admin) | NiceGUI |
| Telegram Bot | aiogram 3 |
| 飞书 Bot | lark-oapi (WebSocket) |
| Discord Bot | discord.py 2 |
| 配置 | TOML (config.toml) |
| 包管理 | uv + hatchling |
| Python | ≥ 3.13 |

## 相关项目

- [open-kiro](https://github.com/aleck31/open-kiro) — Kiro 的 OpenAI 兼容 API 网关

## 许可证

MIT

---

作者：[aleckx](https://aleckx.people.aws.dev/)
