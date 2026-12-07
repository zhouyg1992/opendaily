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
## [2026.12.07 · 周一](daily/zh/2026-12-07.md)

> 今天这批项目透露出一个清晰信号：AI 工具正在从「能跑」走向「能交付」。无论是把文件夹变成 Agent 架构、让代码通过形式化验证，还是用代码直接生成影片，大家不再满足于演示，而是要求结果可复现、可检查、可上线。同时，本地推理和自托管方案继续升温，说明用户对控制权和数据主权的在意程度在提高。

### AI / Agent 工具

* **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** — 一个 Agent Skill，把任意流程、想法或问题设计成 ICM 工作区：用编号文件夹表达执行顺序，用层级表达上下文范围，用纯 Markdown 文件承载状态，从而用目录结构替代编排代码。

  > 灵感：适合做「Agent 架构咨询」或团队模板库：帮非技术团队把现有 SOP 直接改造成可被 Agent 读取的文件夹结构，卖的是迁移方法和行业模板，而不是又一个框架。

* **[DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)** — 一个面向编码 Agent 的 Skill，把任务拆成小块并逐块做形式化验证，再检查块与块之间的组合，目标是解决「Agent 说完成了、实际只差最后 10%」的交付问题。

  > 灵感：可以做成「Agent 交付质量门禁」：嵌入 CI 或代码评审流程，对 Agent 生成的 PR 做分块验证和组合检查，卖给已经大规模用 Agent 写代码的团队。

### AI 基础设施 / 模型

* **[jundot/omlx](https://github.com/jundot/omlx)** — 面向 Apple Silicon 的 LLM 推理服务器，支持连续批处理和 SSD 分层 KV 缓存，并能从 macOS 菜单栏直接管理模型常驻、按需切换和上下文限制。

  > 灵感：机会在「Mac 上的本地模型运维层」：给设计工作室或小团队做模型分组、配额和审计面板，把菜单栏工具升级成团队共享的本地推理网关。

* **[jesdga95/basalt](https://github.com/jesdga95/basalt)** — 针对 NVIDIA Blackwell 优化的本地推理引擎，把 MoE 模型中放不进显存的专家权重放到系统内存，支持多 GPU，并同时提供 OpenAI 与 Anthropic 兼容 API。

  > 灵感：适合做「单机大模型部署包」：面向买了 DGX Spark 或 Blackwell 工作站但缺运维能力的团队，提供模型选型、显存规划和 API 网关的一体化安装。

### 开发工具 / CLI

* **[jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)** — 把任意网站转成 CLI，并让 AI Agent 复用你已登录的 Chrome 会话执行导航、填表、点击和抽取，内置适配器提供确定性的站点命令，减少对页面结构的硬编码依赖。

  > 灵感：可以切「登录态自动化」的合规场景：给运营或财务做带审计日志的浏览器任务执行器，强调确定性回放和权限边界，而不是通用爬虫。

* **[GopeedLab/gopeed](https://github.com/GopeedLab/gopeed)** — 跨平台高速下载管理器，支持 HTTP、FTP、HLS、BitTorrent、磁力和 ed2k，用 Go 加 Flutter 构建，覆盖桌面、移动端和 Web，并有扩展商店。

  > 灵感：更适合作为基础设施或趋势信号：下载器本身难直接变现，但它的扩展机制和协议覆盖可以作为「企业内文件分发网关」的底座，补上权限和审计。

* **[larpcity/larp](https://github.com/larpcity/larp)** — 一个让 Xbox Series 游戏在 Windows 上通过 D3D12 原生运行的兼容层分支，仓库不含任何游戏文件或资产，用户需自备游戏副本，靠社区讨论区提供配置帮助。

  > 灵感：不建议作为创业方向，版权和分发风险太高；但它是观察「主机兼容层社区如何组织测试与排障」的样本，对做兼容性测试工具的人有参考价值。

### 前端 / 设计

* **[satnaing/shadcn-admin](https://github.com/satnaing/shadcn-admin)** — 用 Shadcn 和 Vite 构建的后台管理界面，注重响应式和可访问性，作者把工作中反复搭建的仪表盘组件整理成可复用集合，但明确说明它不是开箱即用的模板。

  > 灵感：机会在「后台界面的最后一公里」：基于它做带权限、审计和多租户的开源管理后台起点，填补组件集合与真正可交付产品之间的空白。

### Skill / 垂直工具

* **[ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)** — 可自托管的 WhatsApp CRM 模板，基于官方 Business API，提供共享收件箱、联系人、销售管道、群发和无代码自动化，MIT 许可，可直接 fork 换品牌部署。

  > 灵感：机会不在重写 CRM，而在「行业化 fork 加托管」：给拉美、东南亚的中小商家做预配置行业模板和代运维，赚部署与支持的钱。

* **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** — 一套用代码做片的风格工具箱，内置 99 种影片风格，每种都配一支完全由代码生成的短片，用户选风格、给故事，编码 Agent 就能产出成片，不依赖视频模型。

  > 灵感：适合切「品牌短视频模板」：把风格库做成企业可定制的视觉规范，让市场团队用自然语言产出符合品牌调性的代码动画，按风格包授权。

[本期 Markdown](daily/zh/2026-12-07.md)

### 往期

#### 2026 年

**12 月**：[7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
