# A-Q_BOT

> 把 **Google Antigravity** 接入 **腾讯官方 QQ 机器人** —— 免第三方协议端、免封号风险，支持**免 API Key 本地会话模式**与 **Gemini SDK 模式**，并附带 **Antigravity 侧边栏原生管理插件（`A-Q_Bot`）**。

---

## 核心特性

- **官方 QQ 机器人通道**：基于腾讯官方 `@tencent-connect/qqbot-connector`（扫码一键创建/绑定机器人）与 `@tencent-connect/qqbot-nodejs`（官方 WebSocket 长连接），无需公网服务器、无需 NapCat / OneBot，支持 **QQ 私聊** 与 **QQ 群 `@机器人` 触发**。
- **双模式 AI 后端**：
  - **Antigravity 本地会话模式（默认，免 API Key）**：直接复用本机 Antigravity 登录态创建对话，支持在 `.env` 中绑定到指定 Antigravity 左侧项目（`AGENT_PROJECT_ID`）、自动归档临时会话（`AGENT_ARCHIVE_SESSION`），并在 QQ 内用 `/model` 实时切换模型。
  - **Gemini Python SDK 模式（可选）**：基于 `google-antigravity` Python SDK，填写 `GEMINI_API_KEY` 即可独立运行（不依赖桌面端会话）。
- **会话记录自动同步 Markdown**：自动将每个 QQ 联系人 / 群聊的多轮对话实时沉淀到指定工作区目录（`AGENT_WORKSPACE`）下的独立 `.md` 文件，并持久化近期上下文记忆。
- **Antigravity 侧边栏原生控制面板（`A-Q_Bot`）**：内置 MCP App 插件，支持一键生成手机 QQ 扫码二维码、热更新 `.env` 配置、启停机器人以及查看实时日志。

---

## 架构一览

```text
手机 QQ / QQ 群
      ⇅  WebSocket 长连接（@tencent-connect/qqbot-nodejs）
qq-gateway/ (Node.js)
      ⇅  HTTP (http://127.0.0.1:18765)
agent-service/ (FastAPI + Antigravity 本地会话 / Python SDK)
      ⇅  自动同步 Markdown 会话记录 & 上下文记忆
工作区目录 (AGENT_WORKSPACE)

Antigravity 侧边栏「A-Q_Bot」插件 (antigravity-plugin/ + plugin-ui/)
```

---

## 快速开始

### 前置依赖

- **Node.js** `>= 20`（已在 v24 验证）
- **uv**（Python 包管理器，用于自动拉起独立 Python 3.12 虚拟环境）
- **Google Antigravity**（若使用默认的免 API Key 本地会话模式）

### 1. 安装依赖

```powershell
# 1) 初始化 Python 3.12 环境与 agent-service 依赖
cd agent-service
uv sync --python 3.12

# 2) 安装 QQ 网关依赖
cd ..\qq-gateway
npm install
```

### 2. 安装 Antigravity 侧边栏插件（推荐）

回到仓库根目录运行一键安装脚本：

```powershell
cd ..
.\install-plugin.ps1
```

重启或刷新 Antigravity 后，左侧边栏顶部会出现 **A-Q_Bot** 入口。

### 3. 扫码绑定 QQ 机器人并启动

- **方式一（推荐，侧边栏面板操作）**：打开 Antigravity 左侧 **A-Q_Bot** → 点击「生成手机 QQ 扫码二维码」并用手机 QQ 扫码 → 如使用免 API Key 会话模式，在任意 Antigravity 对话中让助手执行 `run_daemon.py` 即可上线。
- **方式二（命令行独立运行，适合 Gemini SDK 模式）**：
  ```powershell
  cd qq-gateway
  npm run qr-login   # 扫码绑定并自动写入 .env
  cd ..
  # 在 .env 中填入 GEMINI_API_KEY 并设置 AGENT_BACKEND=gemini_sdk
  .\start.ps1
  ```

---

## QQ 内置指令

在私聊或群聊 `@机器人` 时发送：

- `/help`：查看指令帮助
- `/new` 或 `/reset`：清空当前对话上下文，开启新会话
- `/model <名称>`：切换当前会话模型（例如 `/model flash`、`/model pro`、`/model flash_lite`、`/model default`）

---

## 环境变量说明（`.env`）

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `QQ_APP_ID` | 必填 | QQ 开放平台机器人 AppID（扫码自动写入） |
| `QQ_APP_SECRET` | 必填 | QQ 开放平台机器人 AppSecret（扫码自动写入） |
| `AGENT_BACKEND` | `antigravity_session` | `antigravity_session`（免 API Key）或 `gemini_sdk` |
| `AGENT_PROJECT_ID` | 空 | 绑定到指定的 Antigravity 左侧项目 ID |
| `AGENT_ARCHIVE_SESSION` | `false` | 会话模式下回复后是否自动归档生成的临时对话 |
| `AGENT_WORKSPACE` | 空 | 工作区目录，同时用于存放同步的 `QQ_*.md` 会话记录 |
| `AGENT_MODEL` | 空 | 会话模式默认 `flash`（可选 `flash_lite` / `flash` / `pro`） |
| `AGENT_SYSTEM_PROMPT` | 内置中文助手人设 | 自定义机器人的系统提示词 |
| `AGENT_READ_ONLY` | `false` | 仅 `gemini_sdk` 模式生效：禁用文件与命令工具 |
| `GEMINI_API_KEY` | 空 | 仅 `gemini_sdk` 模式需要，会话模式留空即可 |

---

## 目录结构

```text
A-Q_BOT/
├── agent-service/         # Python FastAPI 桥接服务（支持免 Key 会话与 SDK 双后端）
├── qq-gateway/            # Node.js 腾讯官方 QQ 机器人网关与扫码登录脚本
├── plugin-ui/             # MCP App 前端管理台源码（@modelcontextprotocol/ext-apps）
├── antigravity-plugin/    # 可移植的 Antigravity 侧边栏插件包
├── install-plugin.ps1     # 一键安装侧边栏插件脚本
├── run_daemon.py          # 双进程守护启动器
├── start.ps1              # 本地命令行一键启动脚本
└── .env.example           # 环境变量配置模板
```

## 开源协议

[MIT License](LICENSE)
