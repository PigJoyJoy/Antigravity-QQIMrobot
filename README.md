## A-Q_BOT v0.1.0

将 **Google Antigravity** 接入 **腾讯官方 QQ 机器人**，无需第三方 QQ 协议端（无 OneBot/NapCat 封号风险），支持 **QQ 私聊** 与 **QQ 群聊 `@机器人` 触发**。

### 核心亮点
- **官方 QQ 扫码一键绑定**：内置 `@tencent-connect/qqbot-connector`，终端或可视化面板生成二维码，手机 QQ 扫码即自动获取 `AppID` / `AppSecret` 并通过官方 WebSocket 长连接收发消息。
- **双模式 AI 后端**：
  - **Antigravity 本地会话模式（默认，免 API Key）**：直接复用本机 Antigravity 登录态创建对话，支持绑定指定左侧项目、回复后自动归档临时会话，以及 QQ 内发送 `/model` 实时切换模型。
  - **Gemini Python SDK 模式（可选）**：基于 `google-antigravity` Python SDK，填写 `GEMINI_API_KEY` 即可独立命令行运行。
- **会话记录自动同步 Markdown**：自动把每个 QQ 联系人 / 群聊的多轮对话实时追加到工作区 `QQ_*.md` 文件，并持久化近期上下文记忆。
- **Antigravity 侧边栏原生插件（`A-Q_Bot`）**：内置 MCP App 控制面板，支持一键生成扫码二维码、热修改 `.env` 配置、启停服务与查看实时日志。

### 附件说明
- `a-q-bot-antigravity-plugin-v0.1.0.zip`：Antigravity 侧边栏插件包与一键安装脚本（`install-plugin.ps1`）。
