# Codex 中文一键安装器（Happy AI）

> 最后核查：2026-11-26。在 GitHub 提供的干净云电脑上真装了一遍，Windows 和 macOS（苹果芯片）都通过：装得上、桌面图标正常、命令能启动、再装一次会跳过。没有测登录，也没有在国内网络下测；遇到问题请提 Issue。[测试记录](https://github.com/wutuobangai/codex-cn-installer/actions/workflows/installer-test.yml)

> Codex 中文安装包免费下载，先看[安装说明](https://wutuobangai.top/codex-installer.html)；账号和会员问题，到[阿浩的网站](https://wutuobangai.top)找微信入口。

> ### ⬇️ 不会用 git？下载整合包（安装与登录待真机验）
> **[Windows 版](https://cdn.wutuobangai.com/tools/codex-installer/codex-installer-windows-happyai-v1.0.0.zip)** · **[Mac 版](https://cdn.wutuobangai.com/tools/codex-installer/codex-installer-mac-happyai-v1.0.0.zip)** · [图文说明页](https://wutuobangai.top/codex-installer.html?utm_source=github&utm_medium=readme&utm_campaign=codex-installer-20260924)
>
> 装好了要登录 ChatGPT 账号：**ChatGPT Plus / Pro、Claude Pro / Max、Grok、Gemini 会员正规充值** → [ChatGPT Plus 充值](https://wutuobangai.top/tool.html?id=gpt-plus-recharge&utm_source=github&utm_medium=readme&utm_campaign=codex-installer-20260924) · [Happy AI 官网](https://wutuobangai.top/?utm_source=github&utm_medium=readme&utm_campaign=codex-installer-20260924) · [AI 免费知识库](https://wutuobangai.top/knowledge.html?utm_source=github&utm_medium=readme&utm_campaign=codex-installer-20260924)
>

本工具负责安装软件，默认走 ChatGPT 账号登录；使用本站中转 API 时，请到[国内站工作台](https://wutuobangai.com/workspace.html)的 API 页面使用「一键接入」。一键接入会备份并修改连接设置；本安装器不预填密钥。已有 CC Switch 时，避免两边反复覆盖同一套连接设置。

用于安装 OpenAI 官方的 **Codex**（AI 编程助手），并创建「打开 Codex」桌面入口。脚本提供中文提示，设计为用户级安装；检测到已有 CLI 时会跳过，不保证升级。不内置代理、不预填 key；安装、登录和既有配置保留仍待真机验。

- Windows：双击 `codex-installer/双击安装.bat`
- Mac：双击 `codex-installer/双击安装.command`

第一次打开选「Sign in with ChatGPT」，浏览器登录 ChatGPT 账号即可（OpenAI 官方：免费版也包含 Codex，但额度少；常用建议 Plus / Pro）。

> 本项目由 **Happy AI · 阿浩**（抖音「跟着阿浩玩Ai」）维护 · 官网 https://wutuobangai.top · © Happy AI，保留一切权利。
> Codex 为 OpenAI 官方软件（[openai/codex](https://github.com/openai/codex)，Apache-2.0），安装器只从官方 npm 包 `@openai/codex` 或官方安装脚本安装，不修改它。本工具与 OpenAI 公司无关。
