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
## [2026.12.22 · 周二](daily/zh/2026-12-22.md)

> 今天这批项目透出一个清晰信号：AI 正在从「聊天」走向「动手」——操作桌面、逆向接口、审计模型、控制建筑模型，而配套的安全沙箱、权限确认、设计品味和本地基础设施也在同步补齐。机会不在再做一个 Agent，而在给这些「会动手的 AI」补上可信、可控、可交付的那一层。

### AI / Agent 工具

* **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** — NVIDIA 开源的计算机使用 Agent 与 CLI，可在隔离目标机上跑桌面、浏览器和终端任务，并记录工具审批与操作结果。适合研究 Agent 安全执行的人。

  > 灵感：别再做通用桌面 Agent，做「Agent 执行的审计与回放」：给企业记录每一步操作、审批和失败原因，比 Agent 本身更容易卖进合规场景。

* **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** — 约 10 MB 的 Rust 桌面控制二进制，给任意模型低延迟的屏幕观察与键鼠控制，带点击穿透浮层和本地确认，不依赖 Electron 或 CUDA。

  > 灵感：桌面 Agent 的瓶颈在权限与接管体验。可以围绕它做「人工确认网关」：敏感操作强制本地弹窗批准，卖给需要把 Agent 放进真实办公桌面的团队。

### AI 基础设施 / 模型

* **[google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli)** — Gemini API 的实验性 CLI，让已有 shell 权限的编码 Agent 通过标准命令调用 Gemini 模型、生成素材、分析文件或启动托管 Agent，无需自己写集成。

  > 灵感：模型厂商正把能力做成 Agent 可直接调用的命令行。机会在「多模型路由 CLI」：让一个 Agent 按任务和价格自动挑模型，切的是成本敏感的开发团队。

### 开发工具 / CLI

* **[kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)** — 让浏览器或 Agent 浏览目标网站、抓取 HAR 流量，再由模型生成带类型的 API 客户端，支持 Python、Go、Java 等十余种语言。省掉手工翻 DevTools 的活。

  > 灵感：适合做数据接入外包或内部工具：把「没有公开 API 的老系统」变成可调用的客户端，切的是企业遗留系统集成，而不是爬虫本身。

* **[LewisOrton/tailremote](https://github.com/LewisOrton/tailremote)** — 0.5 MB 原生远程桌面主机，走 Tailscale 与局域网，利用浏览器已支持的 WebRTC HEVC 硬解，替代百兆 Electron 客户端和云账号中继。

  > 灵感：远程桌面被大厂用账号和云中继锁住。可以切自托管团队和 Steam Deck 玩家：卖「零账号、零中继、只走你已有隧道」的配置与支持服务。

### 数据 / 基础设施

* **[Pouzor/homelable](https://github.com/Pouzor/homelable)** — 自托管 homelab 可视化工具，扫描网络、Zigbee 与 Z-Wave 设备，自动生成可交互拓扑图并做健康检查，还提供 REST API 与 MCP Server。

  > 灵感：家庭实验室的痛点是「不知道自己有什么」。可以切小型办公室和托管服务商：把扫描结果直接变成资产清单与告警工单，比画图更接近付费点。

### 安全 / 隐私

* **[NVIDIA/garak](https://github.com/NVIDIA/garak)** — NVIDIA 的 LLM 漏洞扫描器，190 多个探针覆盖幻觉、数据泄露、提示注入、越狱与有害内容生成，可扫裸模型也可扫带护栏的完整应用。

  > 灵感：监管和客户都在要求上线前做模型红队。可以把它包装成持续扫描服务：接入 CI，每次提示词或模型变更自动跑一遍并出报告，切合规交付。

### Skill / 垂直工具

* **[pbakaus/impeccable](https://github.com/pbakaus/impeccable)** — 一套给编码 Agent 用的设计词汇表，用 polish、bolder、critique、audit 等指令把 AI 生成的页面从「模板味」拉回可交付水准，覆盖主流编码工具。

  > 灵感：设计品味正在变成可安装的 Skill。可以按行业做垂直版：电商落地页、医疗官网、政府门户各一套评审清单，卖给不养设计师的小团队。

* **[pascalorg/editor](https://github.com/pascalorg/editor)** — 浏览器优先的开源 3D 建筑编辑器，面向 AECO 与 scan-to-BIM，支持点云参考层，并让 Agent 通过 MCP 读写、校验同一份场景。

  > 灵感：建筑行业的 Agent 缺的是可被机器编辑的场景格式。可以切「扫描到可编辑模型」的交付环节：小装修公司拿点云换报价单，比卖软件更直接。

* **[eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter)** — 中文高性价比生活指南，785 条建议逐条标注成本、收益、证据等级与期刊或官方出处，并附 Agent skill，让模型先查条目再回答并注明出处。

  > 灵感：这是「可引用知识库 + Skill」的样板。可复制到税务、劳动仲裁、医保报销等高频决策领域，卖的是带出处、能追责的答案，而不是泛泛聊天。

[本期 Markdown](daily/zh/2026-12-22.md)

### 往期

#### 2026 年

**12 月**：[22](daily/zh/2026-12-22.md) · [21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
