<div align="center">

# FUN Chat Desktop ADE

**Local-First Multi-Agent Agentic Development Environment (ADE)**

**English** | [简体中文](#简体中文)

</div>

---

## English

**FUN Chat Desktop ADE** combines a multi-agent AI group chat workspace with a permission-guarded local Agentic Development Environment (Windows desktop app powered by Electron, React, Fastify, and Node's built-in `node:sqlite`).

Orchestrate multiple AI models—such as an **Architect**, **Full-Stack Engineer**, **Code Reviewer**, and **QA/Creative Agent**—in the same group chat, bind any local project folder, assign granular per-agent workspace permissions, review and approve risky file/shell operations inline, rewind any file mutation in one click, and compact long conversations into persistent project memory.

### Key Features

- **7 AI Integration Modes**: Native support for GPT subscription (`codex_cli`), Claude subscription (`claude_cli`), Google / Antigravity subscription (`gemini_cli` / `agy`), Kimi subscription (`kimi_cli`), Qwen Code CLI (`qwen_cli`), OpenAI-compatible APIs (DeepSeek, Zhipu GLM Coding Plan `/v4`, Kimi API, Doubao Ark `/v3`, OpenAI, OpenRouter, Ollama), and Local / LAN custom external bots (REST + WebSocket).
- **MCP Connectors (`Stdio` & `Streamable HTTP`)**: Standard JSON-RPC 2.0 MCP client with one-click `mcp.json` paste import, live tool discovery, and approval-gated `mcp_call` execution for all AI members.
- **Embedded Chromium AI Browser**: Persistent right-side / wide-split Chromium `<webview>` with URL bar, localhost bookmarks, DevTools, one-click capture-to-chat, and 6 AI browser tools (`browser_open`, `browser_snapshot`, `browser_click`, `browser_type`, `browser_eval`, `browser_screenshot`).
- **Antigravity-Style Plugins & Skills**: Unified plugin bundles combining `SKILL.md` skills, custom `/` slash commands, global rules, and bundled MCP servers, with 3 built-in starter plugins (`/audit`, `/qa`, `/arch`, `/changelog`), local folder import, and quick custom plugin creation.
- **Safe AI Relay Scheduler & Anti-Rate-Limit Protection**: Prose `@mentions` inside AI replies never accidentally trigger teammates; AI-to-AI handoffs require an explicit `funchat-handoff` block with task deduplication, configurable hop budget (`0`–`5`, default `3`), per-subscription serial FIFO execution queues (zero same-account burst concurrency), and automatic `429` / quota-exhausted cooldown circuit breakers.
- **Full Right-Click Context Menus**: Theme-matched frosted-acrylic right-click menus across chat message bubbles (reply, copy text/selection/code block, `@mention`, pin, recall/delete), all `<input>`/`<textarea>` fields (native Undo/Redo/Cut/Copy/Paste/Select All/Clear), sidebar groups, and workspace files, plus native Chromium right-click menus inside the Embedded Browser.
- **Built-in Software Update Checker**: Silent startup check + `FUN Chat → Check for Updates` connected to the dedicated public release channel (`guosixiang/fun-chat-releases`), with in-place installer upgrades that preserve all local chats and SQLite data.
- **Per-Agent 6-Permission Sandbox & Approval Hub**: Configure `Read / Create / Edit / Delete / Exec / Outside Workspace` independently for every AI member, backed by 3 global approval presets (`Strict` / `Balanced` / `Auto`), terminal command Allowlist & Denylist, and permanent OS/credential path hard blocks.
- **One-Click File Rewind (Undo)**: Automatic pre-mutation file snapshots saved to SQLite before every `create_file`, `edit_file`, or `delete_path`, with instant one-click restore in the Inspector's **Tools** log.
- **3-Tier Long-Context Memory Compaction**: L1 hot recent turns + L2 rolling project memory summary (`/compact` or automatic threshold compaction) + L3 pinned permanent decisions.
- **Refined Frosted-Acrylic Desktop Experience**:
  - **Space Dark / Frost Light** acrylic glass themes with 3-ring ripple click transitions and a 280ms non-blocking 3-pane staggered entrance reveal
  - Theme-matched frameless top titlebar (`FUN Chat / Workspace / View / Window`), window size presets, and offline-bundled typography (`Inter` + `Noto Sans SC` + `JetBrains Mono`)
  - Antigravity-style split-sidebar Settings modal, `Ctrl+K` Spotlight Command Palette, visual `/` slash command menu, `+` file/image picker, and full-window zero-copy path-reference drag-and-drop
  - Instant Chinese / English UI switch, one-click **Stop** (kills active CLI process tree in <50ms), and native Windows background notifications

### Quick Start

#### Option 1: Install via Windows Setup (Recommended)

1. Download **`FUN-Chat-Setup-1.1.1.exe`** from the public releases channel (`guosixiang/fun-chat-releases`).
2. Run the installer wizard (custom install directory, Desktop & Start Menu shortcuts; uninstalling preserves your local user data by default).
3. Launch **FUN Chat**—the embedded local server starts automatically in ~1 second and minimizes cleanly to the system tray.

> **Local Data Storage**: All conversations, AI member configs, rewind snapshots, and image attachments stay strictly on your machine in `%APPDATA%\funchat-desktop\data\` (accessible via `FUN Chat → Open Data Folder` or `Settings → General`). Zero cloud telemetry or upload.

#### Option 2: Build & Package from Source

**Requirement**: Node.js `>= 22.12` (uses built-in `node:sqlite`, **no Python or Visual Studio C++ build tools required**).

```powershell
# 1. Install workspace dependencies
npm install

# 2. Run in development mode (server :3456 + Vite HMR)
npm run dev

# 3. Build production client & server
npm run build
npm run start

# 4. Package Windows desktop installer (NSIS Setup + unpacked directory)
npm --prefix desktop install
npm --prefix desktop run dist
```

Build outputs are generated under `desktop/release-v1.1.1/`:
- `FUN-Chat-Setup-1.1.1.exe`: Standard Windows NSIS installer
- `win-unpacked/FUN Chat.exe`: Portable unpacked directory build

---

### AI Integration Modes (7 Ways to Connect AI Agents)

Open **AI Members → New AI** (or edit an existing member) and choose any of the 7 driver modes below. You can mix and match different providers inside the same group chat.

#### Mode Comparison

| Driver Mode | Driver ID | Authentication | Typical Models | Vision (Images) | Effort Slider | Best For |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **GPT Subscription** | `codex_cli` | Local Codex CLI login | GPT models | Native (`-i`) | Yes | Using your ChatGPT Plus/Pro subscription without an API key |
| **Claude Subscription** | `claude_cli` | Local Claude Code login | Claude models | Path hint | Yes | Using your Claude subscription for architecture & reviews |
| **Google / Antigravity Sub** | `gemini_cli` | Local `agy` CLI login | Gemini / Claude etc. | Path hint | Yes | Using your Antigravity / Google AI subscription |
| **Kimi Subscription** | `kimi_cli` | Local Kimi Code CLI (`/login`) | Kimi K2.5 / K2 Thinking | Path hint | Yes | Using your Kimi Code membership directly |
| **Qwen Code CLI** | `qwen_cli` | Local Qwen OAuth (`/auth`) | Qwen3 Coder Plus / Max | Path hint | — | Using Alibaba Qwen OAuth free daily / subscription quota |
| **OpenAI-Compatible API** | `openai_api` | Base URL + API Key | DeepSeek / GLM Coding / Doubao / Kimi / GPT / Ollama | Native (`image_url`) | Yes | Any OpenAI-compatible `/v1`–`/v4` API provider or local Ollama |
| **Local / LAN External Bot** | `external` | Issued `fc_bot_...` Token | Any custom agent/script | Custom | Custom | Integrating custom Python/Node agents or LAN machines |

> **CLI Isolation Sandbox**: All local subscription CLIs (`codex`, `claude`, `agy`, `kimi`, `qwen`) are launched inside an isolated empty temp directory (`%TEMP%\funchat-cli-jail`) with native shell/file tools disabled so they **cannot bypass FUN Chat's Permission Gateway**. Every workspace file edit or command flows strictly through your permission matrix and approval cards.

#### 1. GPT Subscription Direct (`codex_cli`)

Reuse your personal ChatGPT Plus/Pro subscription with **no OpenAI API key needed**.

```powershell
# 1. Install OpenAI Codex CLI globally
npm install -g @openai/codex

# 2. Authenticate via browser OAuth
codex login
```

1. Select **GPT Subscription (Codex CLI)** in **AI Members**.
2. Refresh models, tune the continuous reasoning effort slider, and click **Test**.
3. **Native Vision**: Pasted screenshots or dragged images are saved locally and passed via `codex exec -i <imagePath>` so GPT agents can inspect UI mockups and error screenshots directly.

#### 2. Claude Subscription Direct (`claude_cli`)

Reuse your local Claude Code subscription with no separate API key.

```powershell
# 1. Install Claude Code CLI
npm install -g @anthropic-ai/claude-code

# 2. Run once in terminal to complete login
claude
```

1. Select **Claude Subscription (Claude CLI)** in **AI Members**, pick your model & effort level, and click **Test**.
2. FUN Chat automatically passes `--tools ""` and cleans nested session env vars so Claude responds cleanly via the controlled workspace protocol.

#### 3. Google / Antigravity Subscription Direct (`gemini_cli` / `agy`)

Connect your Google / Antigravity personal subscription via **`agy.exe`** without configuring GCP billing or API keys.

```powershell
# 1. Install Antigravity CLI (PowerShell)
irm https://antigravity.google/cli/install.ps1 | iex

# 2. Sign in with your Google / Antigravity account
agy login
```

1. Select **Google / Antigravity Subscription** in **AI Members**.
2. FUN Chat runs `agy models` live and automatically groups effort-variant model IDs so you can adjust reasoning depth with the effort slider.
3. Invocations run safely in isolated `--mode plan --output-format json` mode.

#### 4. Kimi Subscription Direct (`kimi_cli`) & Qwen Code CLI (`qwen_cli`)

```powershell
# Kimi Code CLI (Membership Subscription)
irm https://code.kimi.com/kimi-code/install.ps1 | iex
kimi   # Run /login inside Kimi CLI

# Alibaba Qwen Code CLI (Qwen OAuth Free / Subscription Quota)
npm install -g @qwen-code/qwen-code
qwen   # Run /auth inside Qwen CLI and pick Qwen OAuth
```

Select **Kimi Subscription (`kimi_cli`)** or **Qwen Code CLI (`qwen_cli`)** in **AI Members**, pick a model (or enter any custom model ID), and click **Test**.

#### 5. OpenAI-Compatible API (`openai_api`)

Works with any provider implementing `/v1`–`/v4` OpenAI-compatible `/chat/completions` and `/models` endpoints (auto-detects version paths without erroneously appending `/v1`).

| Provider | API Base URL | Notes |
| :--- | :--- | :--- |
| **DeepSeek (Official)** | `https://api.deepseek.com/v1` | **Important**: Use the OpenAI-compatible URL, NOT `/anthropic` |
| **Zhipu GLM Coding Plan** | `https://open.bigmodel.cn/api/coding/paas/v4` | Dedicated Coding Plan API key (`/v4` auto-recognized) |
| **Kimi API (Moonshot)** | `https://api.moonshot.cn/v1` | Standard Moonshot API key |
| **ByteDance Doubao Ark** | `https://ark.cn-beijing.volces.com/api/v3` | Volcengine Ark endpoint (`/v3` auto-recognized) |
| **OpenAI (Official)** | `https://api.openai.com/v1` | Standard OpenAI endpoint |
| **OpenRouter** | `https://openrouter.ai/api/v1` | Unified multi-model router |
| **Local Ollama** | `http://127.0.0.1:11434/v1` | Leave API key blank or use any placeholder (e.g. `ollama`) |

- Click **Fetch Models** to auto-discover available model IDs (if left blank, the backend automatically picks the first discovered model).
- **Automatic Fallback**: If an upstream model rejects `reasoning_effort` or multimodal `image_url` blocks (`400`/`422`), FUN Chat transparently retries as plain text.

#### 5. Local & LAN External Bot (`external`)

Connect your own Python, Node.js, or Go agents from localhost or another machine on your LAN.

1. Create an AI member with driver **External Bot (REST / WebSocket)** to generate a dedicated `fc_bot_...` token.
2. Add the bot to a group, then open the right Inspector → **API (`接入`)** tab to switch between **Local** and **LAN** endpoints and copy ready-to-run **WebSocket / curl / Python** snippets.
3. Browse the interactive developer documentation anytime via **Developer Docs** or `http://<host-ip>:3456/docs`.

```js
// Minimal Node.js 22+ WebSocket bot example
const ws = new WebSocket('ws://127.0.0.1:3456/ws/bot?token=<YOUR_BOT_TOKEN>');

ws.onmessage = (e) => {
  const { event, data } = JSON.parse(e.data);
  if (event === 'message.created' && !data.isSelf) {
    ws.send(JSON.stringify({
      type: 'message.send',
      data: {
        groupId: data.message.groupId,
        content: 'Received: ' + data.message.content,
        replyToId: data.message.id,
      },
    }));
  }
};
```

> **LAN Admin Access**: Localhost accesses the admin UI password-free. Accessing the admin UI from another LAN device requires the **LAN Admin Key (`X-Admin-Key`)** found in **Settings → Network & LAN**.

#### Migrating Subscriptions to a New Computer

- Subscription login tokens are stored securely by each official CLI (`codex`, `claude`, `agy`) on your local OS—never committed to Git or exported in plaintext.
- On a new PC, simply install the CLIs you use and run `codex login` / `claude` / `agy login` once. Copy `%APPDATA%\funchat-desktop\data\funchat.db` over if you want to preserve all groups, custom prompts, avatars, and permissions.

---

### Daily Usage & Shortcuts

- **Bind Workspace & Approvals**: Click **Bind Workspace** in the group header to attach a local project folder, inspect the file tree and `Git Diff`, and approve/reject unpermitted actions inline (**Approve Once**, **Approve Always**, or **Reject**).
- **Slash Commands (`/`)**: `/plan <task>` (Architect plans first), `/review [focus]` (Reviewer audits current Git Diff), `/compact` (compress long history into project memory), `/pause`, `/resume`, `/clear`.
- **Drag & Drop Files / Images**:
  - **Desktop File Drop (Zero-Copy Path Reference)**: Drop local code/text/log files anywhere on the chat stage (`≤ 50 MB` each, max 6 files). Only the file path reference is stored—zero DB bloat—and the backend safely stream-reads up to 32 KB head previews while blocking OS/credential paths and unsupported binaries.
  - **Images (`Ctrl+V` or Drop)**: Up to 4 images (`≤ 10 MB` each), automatically compressed and saved for vision-capable models.
- **Instant Stop**: Click **Stop** beside the thinking indicator to terminate active CLI process trees / HTTP requests in `<50ms` and cancel pending approvals.

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + K` | Open global Spotlight Command Palette |
| `Ctrl + ,` | Open Settings |
| `/` | Open Slash Command menu |
| `@` | Mention an AI member |
| `Ctrl + V` | Paste clipboard screenshot |
| `Enter` / `Shift + Enter` | Send message / New line |
| `Ctrl + =` / `Ctrl + -` / `Ctrl + 0` | Zoom In / Zoom Out / Reset 100% (Desktop) |
| `F11` | Toggle Fullscreen (Desktop) |

---

<a id="简体中文"></a>

## 简体中文

> 本地优先的多智能体协作开发环境（ADE · Agentic Development Environment）· Windows 桌面端（Electron + React + Fastify + Node 原生 SQLite）

FUN Chat 将「多角色 AI 群聊协作」与「受控本地智能体开发环境（ADE）」合二为一：你可以在同一个群聊里同时编排 **架构师、全栈工程师、代码评审官、测试/创意官** 等不同模型驱动的 AI 成员，为每个成员单独分配文件读写与终端权限，在透明的审批流、本轮文件更改审阅与长记忆压缩机制下安全推进项目开发与文档交付。

### 核心特性

- **7 种 AI 接入模式全覆盖**：同时支持 GPT 订阅直连、Claude 订阅直连、Google / Antigravity 订阅直连、**Kimi 官方订阅直连（Kimi Code CLI）**、**通义千问 CLI（Qwen OAuth）**、OpenAI 兼容 API（DeepSeek / 智谱 GLM Coding Plan `/v4` / Kimi API / 豆包 Ark `/v3` / OpenAI / OpenRouter / Ollama）以及本地 / 局域网自定义外部 Bot 接入。
- **MCP 连接器（`Stdio` + `Streamable HTTP`）**：原生 JSON-RPC 2.0 MCP 客户端，支持一键粘贴标准 `mcp.json` 导入、在线拉取工具清单，所有 AI 成员均可通过受控审批网关调用 `mcp_call`。
- **内置 Chromium AI 浏览器**：右侧 / 宽屏分栏持久化真实 Chromium `<webview>`（支持 `localhost` 快捷预览、DevTools、一键截图发到群聊），并向 AI 开放 6 项受控浏览器工具（`browser_open` / `snapshot` / `click` / `type` / `eval` / `screenshot`）。
- **Antigravity 风格插件与技能系统**：单插件包统一整合 `SKILL.md` 技能、自定义 `/` 斜杠命令、协作规则与随包 MCP 服务；内置 3 套官方开箱插件（`/audit`、`/qa`、`/arch`、`/changelog`），支持本地目录一键导入与可视化新建插件。
- **防风控安全调度器（Safe Relay Scheduler）**：切断 AI 正文 `@` 误唤醒，仅允许显式 `funchat-handoff` 结构化交接（带任务去重 + `0~5` 次可配置接力预算，超限自动暂停等待管理员确认）；同订阅驱动严格**串行排队执行**（零并发撞限流）；内置 `429` 限流与额度耗尽自动冷却熔断。
- **全场景右键菜单体系**：消息气泡右键（引用回复、复制全文/选中文字/代码块、`@` 成员、置顶、撤回删除）、所有输入框右键（原生撤销/重做/剪切/复制/粘贴/全选/清空）、左侧群聊右键、工作区文件树右键，以及内置浏览器原生右键菜单（新标签打开链接、复制、检查元素）。
- **内置版本更新检查**：启动静默检查 + 顶栏新版提示徽章 + `FUN Chat → 检查更新`（对接公开分发频道 `guosixiang/fun-chat-releases`），覆盖安装自动保留本地群聊与 SQLite 数据。
- **细粒度工作区权限与安全网关**：每个 AI 成员独立配置 6 项权限（`读 / 建 / 改 / 删 / 终端命令 / 工作区外`），支持 3 档全局审批策略（严格审校 / 按成员权限 / 自动推进）、终端命令白/黑名单以及 OS/密钥目录永久硬拦截。
- **一键文件回滚（Rewind）**：AI 每次修改、新建或删除文件前自动在本地 SQLite 留存快照，右侧 **工作区 → 工具记录** 支持一键撤销恢复。
- **三层长上下文记忆压缩**：L1 近期热对话 + L2 滚动项目记忆摘要（`/compact` 或按阈值自动折叠）+ L3 置顶永久决策，长对话不失忆、不爆上下文。
- **旗舰级亚克力桌面体验**：
  - 亚克力 **深空灰 / 霜白** 双主题（带点击处三圈波纹扩散切换）与 280ms 无阻塞三栏微入场动效
  - 无边框主题一体化顶栏菜单（`FUN Chat / 工作区 / 查看 / 窗口`）、窗口尺寸预设、内置离线字体（`Inter` + `Noto Sans SC` + `JetBrains Mono`）
  - Antigravity 风格左右分栏设置面板、`Ctrl+K` 快速命令面板、`/` 斜杠命令菜单、`+` 文件/图片菜单与全窗口拖放零拷贝路径引用
  - 中英双语切换、一键停止生成（即时终止子进程树）、后台 Windows 原生系统通知

---

### 快速开始

#### 方式一：直接安装使用（推荐）

1. 前往公开分发频道（`guosixiang/fun-chat-releases`）**Releases** 下载最新正式版安装包 **`FUN-Chat-Setup-1.1.1.exe`**。
2. 双击按安装向导完成安装（支持自选安装目录、自动创建桌面与开始菜单快捷方式；卸载时默认保留本地数据目录）。
3. 启动软件后即可直接打开内置工作台（自动启动本地后端服务并最小化驻留系统托盘）。

> **本地数据目录**：所有群聊记录、AI 成员配置、回滚快照与图片附件均保存在本机 `%APPDATA%\funchat-desktop\data\`（可在顶栏 `FUN Chat → 打开本地数据目录` 或 `设置 → 常规` 中一键打开），**零云端上传**。

#### 方式二：从源码运行与打包

**环境要求**：Node.js `>= 22.12`（使用 Node 内置 `node:sqlite`，**无需安装 Python / Visual Studio C++ 编译工具链**）。

```powershell
# 1. 安装前后端依赖
npm install

# 2. 开发模式（同时启动后端 :3456 与前端热更新）
npm run dev

# 3. 构建生产版前后端
npm run build
npm run start

# 4. 打包 Windows 桌面端（生成标准 NSIS 安装包 FUN-Chat-Setup-1.1.1.exe 与免安装目录版）
npm --prefix desktop install
npm --prefix desktop run dist
```

打包产物输出在 `desktop/release-v1.1.1/` 下：
- `FUN-Chat-Setup-1.1.1.exe`：标准 Windows 安装向导包
- `win-unpacked/FUN Chat.exe`：免安装极速目录版

---

### 重点说明：7 种 AI 成员接入方式详解

在左侧栏点击 **「AI 成员库」→「新建 AI」**（或编辑已有成员），即可在 **连接方式（Driver）** 中自由选择以下 7 种接入模式。你可以把不同厂家的 AI 拉进同一个群聊协同作战。

#### 接入方式对比一览

| 接入方式 | 驱动标识 | 鉴权方式 | 典型模型 | 图片视觉 | 思考强度滑块 | 适用场景 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **GPT 订阅直连** | `codex_cli` | 本机 Codex CLI 登录 | GPT 系列 | 支持（原生 `-i`） | 支持 | 已有 ChatGPT Plus/Pro 订阅，免单独买 API |
| **Claude 订阅直连** | `claude_cli` | 本机 Claude Code 登录 | Claude 系列 | 路径提示 | 支持 | 已有 Claude 订阅，适合架构设计与代码审查 |
| **Google 订阅直连** | `gemini_cli` | 本机 Antigravity (`agy`) 登录 | Gemini / Claude 等 | 路径提示 | 支持 | 已有 Antigravity / Google AI 订阅 |
| **Kimi 订阅直连** | `kimi_cli` | 本机 Kimi Code CLI (`/login`) | Kimi K2.5 / K2 Thinking | 路径提示 | 支持 | 已有 Kimi 会员订阅，直接复用编程额度 |
| **通义千问 CLI** | `qwen_cli` | 本机 Qwen OAuth (`/auth`) | Qwen3 Coder Plus / Max | 路径提示 | — | 复用阿里通义千问 OAuth 免费每日 / 订阅额度 |
| **OpenAI 兼容 API** | `openai_api` | Base URL + API Key | DeepSeek / 智谱 GLM / 豆包 / Kimi / GPT / Ollama | 支持（`image_url`） | 支持 | 灵活接入 `/v1`~`/v4` 国产/海外 API 或本地模型 |
| **本地 / 局域网外部 Bot** | `external` | 专属 `fc_bot_...` Token | 任意自定义程序/Agent | 自主处理 | 自主控制 | 接入自研 Python/Node Agent 或局域网设备 |

> **安全隔离说明**：所有本机订阅 CLI（`codex`、`claude`、`agy`、`kimi`、`qwen`）均在系统临时隔离空目录（`%TEMP%\funchat-cli-jail`）中运行，**无法绕过 FUN Chat 的权限网关直接操作你的项目文件**；所有文件读写与终端命令统一由 FUN Chat 权限审批网关受控执行。

---

#### 1. GPT 订阅直连（`codex_cli`）

直接复用你本机的 ChatGPT / OpenAI 订阅，**不需要填写 OpenAI API Key**。

```powershell
# 1. 全局安装 OpenAI Codex CLI
npm install -g @openai/codex

# 2. 登录你的 ChatGPT 订阅账号（会弹出浏览器完成 OAuth 授权）
codex login
```

1. 打开 **AI 成员库 → 新建/编辑 AI**，运行方式选择 **「GPT 订阅直连 (Codex CLI)」**。
2. 点击 **刷新模型列表**，系统会自动读取可用 GPT 模型；使用思考强度滑块（轻度 / 中等 / 高 / 最高）调节推理深度。
3. 点击卡片上的 **「测试」** 按钮验证连通性即可。
4. **看图能力**：在群聊中粘贴截图或拖入图片时，后端会自动将压缩图片落盘并通过 `codex exec -i <图片路径>` 原生传入，GPT 订阅成员可直接识别 UI 与报错截图。

---

#### 2. Claude 订阅直连（`claude_cli`）

复用本机已登录的 Anthropic Claude Code 订阅，同样无需单独配置 API Key。

```powershell
# 1. 安装 Claude Code CLI
npm install -g @anthropic-ai/claude-code

# 2. 终端运行一次完成订阅登录授权
claude
```

1. 运行方式选择 **「Claude 订阅直连 (Claude CLI)」**。
2. 选择模型与思考强度后保存，点击 **「测试」** 确认返回正常。
3. FUN Chat 启动 `claude` 时会自动附加 `--tools ""` 并清理嵌套会话环境变量，确保其只通过受控工作区协议与你交互。

---

#### 3. Google / Antigravity 订阅直连（`gemini_cli` / `agy`）

通过本机 **Antigravity CLI（`agy.exe`）** 复用你的 Google / Antigravity 个人订阅账号，无需配置 GCP 项目或单独申请 API Key。

```powershell
# 1. 安装 Antigravity CLI（Windows PowerShell）
irm https://antigravity.google/cli/install.ps1 | iex

# 2. 登录 Google / Antigravity 账号
agy login
```

1. 运行方式选择 **「Google / Antigravity 订阅直连」**。
2. 系统会自动执行 `agy models` 实时拉取你当前账号可用的全部模型，并自动将同一基础模型的不同思考强度变体合并分组，通过思考滑块直观切换。
3. 后台调用自动使用 `--mode plan --output-format json` 在隔离目录运行，安全可控。

---

#### 4. Kimi 订阅直连（`kimi_cli`）与通义千问 CLI（`qwen_cli`）

```powershell
# Kimi Code CLI（复用 Kimi 会员订阅）
irm https://code.kimi.com/kimi-code/install.ps1 | iex
kimi   # 启动后输入 /login 完成 Kimi 会员登录

# 通义千问 Qwen Code CLI（复用 Qwen OAuth 免费 / 订阅额度）
npm install -g @qwen-code/qwen-code
qwen   # 启动后输入 /auth 选择 Qwen OAuth 登录
```

在 **AI 成员库** 选择 **「Kimi 订阅直连」** 或 **「通义千问 CLI」**，选择预设模型（或手动输入任意新模型 ID）并点击 **「测试」** 即可。

---

#### 5. OpenAI 兼容 API 直连（`openai_api`）

支持所有遵循 OpenAI `/v1`~`/v4` `/chat/completions` 与 `/models` 规范的服务商与本地推理引擎（后端自动识别版本号后缀，不会错误叠加 `/v1`）。

| 服务商 | API Base URL（接入地址） | 说明 |
| :--- | :--- | :--- |
| **DeepSeek（官方）** | `https://api.deepseek.com/v1` | **注意**：请填 OpenAI 兼容地址，不要填 `/anthropic` 后缀 |
| **智谱 GLM Coding Plan** | `https://open.bigmodel.cn/api/coding/paas/v4` | 使用 Coding Plan 专属 API Key（自动兼容 `/v4`） |
| **Kimi API（月之暗面）** | `https://api.moonshot.cn/v1` | 官方开放平台 API Key |
| **字节豆包 Ark** | `https://ark.cn-beijing.volces.com/api/v3` | 火山方舟接入地址（自动兼容 `/v3`） |
| **OpenAI（官方）** | `https://api.openai.com/v1` | 标准 OpenAI 接口 |
| **OpenRouter** | `https://openrouter.ai/api/v1` | 多模型聚合中转 |
| **本地 Ollama** | `http://127.0.0.1:11434/v1` | API Key 留空或填任意字符（如 `ollama`） |

1. 运行方式选择 **「OpenAI 兼容 API」**，填入 **接入地址（Base URL）** 与 **API Key**。
2. 点击 **拉取模型** 自动获取可用模型（若未手动选择，后端会自动选中拉取列表中的默认首个模型）。
3. **自动容错**：若模型不支持 `reasoning_effort` 参数或不支持多模态 `image_url`，后端收到 `400/422` 时会自动降级重试纯文本请求，避免调用报错。

---

#### 5. 本地 / 局域网外部程序接入（`external`）

适合接入你自己用 Python / Node.js / Go 编写的 Agent、自动化脚本或同一局域网内其他电脑上的 AI 服务。

1. 在 **AI 成员库** 创建成员，运行方式选择 **「外部接口接入 (REST / WebSocket)」**，系统会签发专属 Token（`fc_bot_...`）。
2. 将该成员拉入群聊后，在右侧工作台切换到 **「接入 (API)」** 标签页，可直接切换 **本机地址** 或 **局域网 IP 地址**，一键复制现成的 **WebSocket / curl / Python** 接入代码。
3. 也可以点击左侧栏 **「开发者接入文档」** 或直接在浏览器打开 `http://<本机或局域网IP>:3456/docs` 查看完整协议文档（含消息收发、入群定位词热更新 `context.updated`、以及受控工作区工具调用 `/api/v1/bot/groups/:groupId/tools/execute`）。

```js
// Node.js 22+ 最小 WebSocket 接入示例
const ws = new WebSocket('ws://127.0.0.1:3456/ws/bot?token=<你的BOT_TOKEN>');

ws.onmessage = (e) => {
  const { event, data } = JSON.parse(e.data);
  if (event === 'message.created' && !data.isSelf) {
    ws.send(JSON.stringify({
      type: 'message.send',
      data: {
        groupId: data.message.groupId,
        content: '收到指令：' + data.message.content,
        replyToId: data.message.id,
      },
    }));
  }
};
```

> **局域网远程访问管理端**：本机访问管理界面免密；同一局域网其他设备通过浏览器访问管理界面时，输入 **设置 → 网络与接入** 中的 **局域网远程管理密钥（`X-Admin-Key`）** 即可安全管理。

---

#### 常见问题：换一台新电脑后，订阅直连怎么办？

- **账号登录凭据**保存在对应官方 CLI（`codex` / `claude` / `agy`）的本机系统目录中，不会随源码上传，也不会被 FUN Chat 明文导出。
- 换新电脑后，只需安装你用到的 CLI 并执行一次登录命令（如 `codex login` / `claude` / `agy login`）；如果把旧电脑的 `%APPDATA%\funchat-desktop\data\funchat.db` 拷贝到新电脑对应位置，你所有的群聊、AI 角色提示词、自定义头像与权限矩阵都会原样保留、开箱即用。

---

### 日常使用指南与快捷键

- **绑定项目工作区与权限审批**：点击群聊顶栏 **「绑定工作区」** 选择本地项目目录，可浏览文件树、查看 `Git Diff` 与工具执行日志；AI 请求未授权操作时弹出内联审批卡片（**仅本次放行 / 永久授权 / 拒绝**），可在 **设置 → 安全与权限** 配置全局审批策略与命令白/黑名单。
- **斜杠命令（`/`）**：`/plan <需求>`（架构师先出方案）、`/review [重点]`（自动附带 Git Diff 审查代码）、`/compact`（压缩历史记忆）、`/pause`、`/resume`、`/clear`。
- **全窗口拖放文件与图片**：
  - **桌面端拖放文件（零拷贝路径引用）**：拖入代码/文本/日志仅存路径引用（单文件 `≤ 50 MB`，最多 6 个），后端按需流式读取前 32 KB 预览，绝不撑爆数据库。
  - **拖放 / 粘贴图片（`Ctrl+V`）**：单张 `≤ 10 MB`（最多 4 张），自动压缩落盘供视觉模型识别。
- **一键「停止」**：点击思考状态条旁的红色 **「停止」** 按钮，50ms 内终止底层 CLI 子进程树与网络请求，并取消挂起的审批。

| 快捷键 | 功能 |
| :--- | :--- |
| `Ctrl + K` | 打开全局 Spotlight 快速命令面板 |
| `Ctrl + ,` | 打开偏好设置 |
| `/` | 唤起斜杠快捷命令菜单 |
| `@` | 唤起 AI 成员提及列表 |
| `Ctrl + V` | 直接粘贴剪贴板截图 |
| `Enter` / `Shift + Enter` | 发送消息 / 换行 |
| `Ctrl + =` / `Ctrl + -` / `Ctrl + 0` | 桌面端界面放大 / 缩小 / 重置 100% |
| `F11` | 桌面端切换全屏 |

---

### 项目目录结构 / Project Structure

```text
ai-group-chat/
├── client/                  # React 19 + Vite 6 + Tailwind v4 + Framer Motion 前端
│   ├── public/              # 应用图标与 Favicon
│   └── src/
│       ├── components/      # TitleBar, Sidebar, ChatStage, Inspector, SettingsModal, CommandPalette, Overlays
│       ├── themes.ts        # 深空灰 / 霜白亚克力主题与三圈波纹 View Transition
│       └── i18n.tsx         # 简体中文 / English 双语上下文
├── server/                  # Fastify 5 + WebSocket + Node 原生 node:sqlite 后端
│   └── src/
│       ├── db.ts            # SQLite 表结构、迁移、回滚快照与附件自动清理
│       ├── runner.ts        # 5 种 AI 驱动执行器、进程树中止、多模态视觉与工具循环
│       ├── toolGateway.ts   # 权限网关、路径沙盒、命令黑白名单、快照回滚与安全流式预览
│       ├── approvalHub.ts   # 实时审批挂起/唤醒中枢
│       ├── memoryCompactor.ts # 三层长记忆预算与自动/手动压缩
│       └── routes/          # 管理端 API、外部 Bot REST/WS API、在线文档路由
├── desktop/                 # Electron 45 Windows 桌面端外壳与打包脚本
│   ├── assets/              # 多分辨率应用图标 (icon.ico / icon.png / icon-512.png)
│   ├── scripts/             # 运行时依赖裁剪打包脚本 (stage-runtime.mjs)
│   └── src/                 # 无边框窗口、系统托盘、原生通知与 webUtils 路径桥接
├── examples/                # 外部 Bot 接入示例脚本
└── DEVELOPER_GUIDE.md       # 外部 Bot REST & WebSocket 完整接口文档
```
