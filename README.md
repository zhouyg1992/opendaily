<div align="center">
  <img src="assets/logo.svg?v=3" alt="OpenDaily" width="300">
  <br>
  <p>每天 10 个值得一看的开源项目，给正在找方向的人一点灵感。<br>
  项目来自 GitHub 热榜、新项目搜索和 Hacker News，每期写清楚可以怎么借、从哪切入。</p>
  <p><a href="daily/zh/"><strong>全部日报→</strong></a></p>
  <p><a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a></p>
  <p><a href="README.en.md">English</a></p>
</div>

---

<!-- DIGEST:START -->
## [2026.12.12 · 周六](daily/zh/2026-12-12.md)

> 今天这批项目透露出一个清晰信号：AI 工具正从「能跑」转向「好用且可控」。本地模型、模型路由、自托管网关和编码代理的工程化插件密集出现，说明开发者不再满足于调用 API，而是想把成本、隐私和流程攥在自己手里。

### AI / Agent 工具

* **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** — Google 开源的 AI 编码插件，用「大象」保留项目上下文起草规格，用「金鱼」在没有先前对话的情况下独立评审，专门暴露未言明的假设和盲点。

  > 灵感：面向用 Claude Code、Codex 做规格评审的工程团队。切「AI 自审不可靠」的痛点，把上下文隔离做成流程，而不是让同一个会话自己检查自己。

* **[Prism-Shadow/penguin-harness](https://github.com/Prism-Shadow/penguin-harness)** — 自称「自进化 Harness OS」，让多个代理应用共享模型 token 和 Agent Memory，在模型不变的情况下通过 harness 层自我改进，覆盖桌面、Web、CLI 和 SDK。

  > 灵感：面向同时跑多个代理应用的开发者。切「token 和记忆复用」这个点，把 harness 做成基础设施层，而不是再做一个代理框架。

### AI 基础设施 / 模型

* **[51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai)** — 一条命令检测设备硬件，从数百个本地模型中挑出最适合的未审查版本，自动安装并调优 Ollama 配置，支持电脑和手机，完全离线。

  > 灵感：面向在意隐私、不想被云端模型拒绝回答的用户。切「本地模型选型太难」这个痛点，把硬件匹配和参数调优做成开箱即用的安装器。

* **[router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)** — 把 Antigravity、Codex、Claude Code 等命令行工具包装成 OpenAI、Gemini、Claude 兼容的 API 服务，让现有客户端直接复用这些 CLI 背后的模型额度。

  > 灵感：适合想统一管理多个 CLI 账号和模型来源的团队。切「API 兼容层」这个位置，做本地代理和账号池，而不是再做一个聊天前端。

* **[weave-os/router](https://github.com/weave-os/router)** — 面向代理系统的模型路由器，用 HMM 分类器在 50 毫秒内为每个请求选择模型，兼容 Anthropic、OpenAI、Gemini API，声称可降本 40% 到 70%。

  > 灵感：适合已经在多模型上花钱的团队。切「按任务难度自动降级」场景，和手动切换模型相比，价值在于不改客户端代码就能省成本。

### 开发工具 / CLI

* **[Ray-lea/Argus](https://github.com/Ray-lea/Argus)** — 用 Rust 和 GPUI 重写的 Windows 任务管理器，直接调用原生接口，冷启动和排序速度比系统自带快一个数量级，还提供 30 天资源历史、CPU 温度和磁盘健康。

  > 灵感：面向被系统任务管理器拖慢的 Windows 开发者和运维。切「卡顿时快速定位进程」场景，用保留历史数据做差异化，而不是只拼界面。

### 数据 / 基础设施

* **[garethgeorge/backrest](https://github.com/garethgeorge/backrest)** — 基于 restic 的 Web UI 和编排器，把 restic 命令行包装成可视化界面，支持创建仓库、浏览快照和恢复文件，单二进制分发，后台按策略调度备份。

  > 灵感：面向想用 restic 但不想记命令的自托管用户。切「备份可视化」这个缺口，和单纯做定时任务相比，价值在于让恢复操作变得可点。

### 安全 / 隐私

* **[pocket-id/pocket-id](https://github.com/pocket-id/pocket-id)** — 通过 OpenID Connect 认证的 OAuth 2.0 提供商，只支持 passkey 登录，没有密码。目标是给简单场景一个比 Keycloak、ORY Hydra 轻得多的自托管身份方案。

  > 灵感：面向自托管一堆内部工具、被 Keycloak 配置劝退的团队。切「无密码登录」这个体验差异，先做小团队 SSO，再往企业扩展。

### Skill / 垂直工具

* **[abhinavxd/libredesk](https://github.com/abhinavxd/libredesk)** — 单二进制自托管的客服台，把邮件、在线聊天和 WhatsApp 收进一个共享收件箱，带帮助中心和 AI 能力，定位是 Intercom、Zendesk 的轻量替代。

  > 灵感：面向想自托管客服、又不想上 Chatwoot 复杂度的中小团队。切「单二进制部署」这个卖点，卖给有合规要求或预算敏感的公司。

* **[spin311/epic-free-games-claim](https://github.com/spin311/epic-free-games-claim)** — 浏览器扩展，定时检查 Epic、Steam、GOG、IndieGala 和 Prime Gaming 的免费游戏并自动领取，支持 Chrome 和 Firefox，开源且免费。

  > 灵感：面向不想手动蹲免费游戏的重度玩家。切「自动领取」这个极窄场景，靠多平台覆盖和定时策略建立粘性，而不是做游戏库管理。

[本期 Markdown](daily/zh/2026-12-12.md)

### 往期

#### 2026 年

**12 月**：[12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
