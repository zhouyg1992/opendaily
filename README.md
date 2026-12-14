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
## [2026.12.14 · 周一](daily/zh/2026-12-14.md)

> 今天这批项目透出一个清晰的信号：AI 正在从「模型能力」转向「落地配套」。无论是把文档检索从向量库拉回推理、把编码代理塞进终端，还是给代理做插件与记忆层，真正被反复打磨的是让 AI 在真实工作流里可靠运转的那层胶水。同时，自托管与个人数据主权项目持续升温。

### AI / Agent 工具

* **[AgnesAI-Labs/agnes-harness](https://github.com/AgnesAI-Labs/agnes-harness)** — 面向前向部署工程师的可插拔代理框架，强调把每次客户部署沉淀为可复用插件，并给代理加上记忆与系统分层。适合要把 AI 真正嵌进客户现场流程的团队。

  > 灵感：切企业交付场景：把一次性定制变成插件资产库，降低第二个客户的交付成本。与通用 agent 框架相比，它卖的是部署可复用性而非模型编排。

### AI 基础设施 / 模型

* **[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** — 面向复杂文档的 RAG 框架，放弃向量库和分块，改用推理在文档结构上检索，并给出行级引用。对受够了向量检索召回不稳、引用不可信的团队，是一个值得重新评估的技术路线。

  > 灵感：切合同、财报、法规这类长结构化文档的问答场景，卖点是可追溯引用而非相似度。做垂直文档助手时，可把它当作检索层替换掉向量库。

* **[Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2)** — 开源大规模视频生成模型，这代引入 MoE 架构，在算力不变的前提下扩大模型容量。对需要可控成本做视频生成的团队，是少数可自部署的强基线。

  > 灵感：更适合作为基础设施而非直接产品：在其上做行业微调、推理加速或托管 API，比从零训练现实得多。重点看显存与推理成本。

### 开发工具 / CLI

* **[charmbracelet/crush](https://github.com/charmbracelet/crush)** — 终端里的编码代理，支持多模型随时切换并保留上下文，借助 LSP 获取代码上下文，可通过 MCP 扩展。对不想被单一模型或 IDE 绑定的开发者，是轻量选择。

  > 灵感：机会不在再造一个编码代理，而在围绕它的 MCP 服务与团队工作流集成，比如把 CI 失败、告警实时推入会话。可做垂直领域的 MCP 连接器。

### 前端 / 设计

* **[DouyinFE/semi-design](https://github.com/DouyinFE/semi-design)** — 抖音团队开源的 React 设计系统与组件库，内置三千多个设计 Token，主打设计到代码一键转换与 Figma 插件。适合要统一设计语言又要接入 AI 生成界面的团队。

  > 灵感：面向中后台与设计系统建设场景，差异化在设计 Token 与代码的双向打通。可围绕设计规范治理或 AI 生成 UI 的落地校验做工具。

### 数据 / 基础设施

* **[bookorbit/bookorbit](https://github.com/bookorbit/bookorbit)** — 自托管的电子书、PDF、有声书与漫画库，支持多端同步阅读进度、标注和状态，兼容 KOReader 与 Kobo。对想摆脱平台锁定、自己掌控书库的人，是完整的替代方案。

  > 灵感：面向重度阅读者和家庭共享场景，差异化在跨设备进度同步与 OPDS 生态。可围绕托管部署、书库迁移或阅读数据看板做增值服务。

* **[hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet)** — 面向后台任务、AI 代理与持久化工作流的编排引擎，支持 Python、TypeScript、Go、Ruby，自带队列、重试、实时监控与告警。对要跑长时代理任务的团队是实用底座。

  > 灵感：定位基础设施：代理产品的可靠性瓶颈常在任务重试与可观测性。可基于它做行业工作流模板或托管运维，而不是重造调度器。

### 安全 / 隐私

* **[moonD4rk/HackBrowserData](https://github.com/moonD4rk/HackBrowserData)** — 命令行工具，可从二十款浏览器中解密导出密码、Cookie、历史等数据，覆盖三大桌面系统。定位是授权渗透测试、应急响应与数字取证。

  > 灵感：不适合做消费产品，但可嵌入企业终端取证或内部安全审计流程。真正机会在配套的合规授权、证据链留存与报告生成层。

### Skill / 垂直工具

* **[elie222/inbox-zero](https://github.com/elie222/inbox-zero)** — 开源的 AI 邮件助手兼邮件客户端，能整理收件箱、预写回复、管理日历，还可从 Slack 或 Telegram 远程操作。对想摆脱订阅制 AI 邮件工具的人是可自托管替代。

  > 灵感：切中小企业与注重隐私的个人用户，卖点是可自托管和可定制规则。可围绕行业化回复模板或与 CRM 打通做差异化，而非拼通用收件箱整理。

* **[Anjok07/ultimatevocalremovergui](https://github.com/Anjok07/ultimatevocalremovergui)** — 本地运行的人声分离工具，用深度模型把歌曲拆成人声、伴奏、鼓和贝斯，新版重写界面并内置模型下载中心。对做翻唱、卡拉 OK 和音频二次创作的人是成熟工具。

  > 灵感：机会不在重做分离算法，而在围绕它的批量处理与工作流封装，比如给播客或短视频创作者做一键分轨加混音的服务。

[本期 Markdown](daily/zh/2026-12-14.md)

### 往期

#### 2026 年

**12 月**：[14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
