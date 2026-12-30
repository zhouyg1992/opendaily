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
## [2026.12.30 · 周三](daily/zh/2026-12-30.md)

> 今天的项目集中指向同一个信号：AI 正在从「能写代码」走向「能按工程规范做事」，技能包、审计流程和可验证产出成为新的分水岭；同时，本地优先、数据自持的工具在多个垂直场景里重新抬头。

### AI 基础设施 / 模型

* **[google/langextract](https://github.com/google/langextract)** — Google 的 Python 库，用 LLM 从非结构化文本抽取结构化信息，强调精确的原文溯源和交互式可视化，适合医疗、法律、金融等需要核对出处的高准确场景。

  > 灵感：切「可溯源的文档抽取」：面向合规敏感的行业做抽取流水线，把每个字段映射回原文位置，和通用抽取方案差在可审计与人工复核效率。

### 开发工具 / CLI

* **[AprilNEA/OpenLogi](https://github.com/AprilNEA/OpenLogi)** — 用 Rust 写的罗技外设本地优先替代方案，通过 HID++ 重映射按键、DPI 和 SmartShift，无需账号与遥测，支持 macOS、Linux 和 Windows，适合反感官方软件臃肿的用户。

  > 灵感：可借「本地优先的硬件配置层」：把外设配置做成可同步的配置文件，面向多设备开发者和 Linux 用户，和官方方案差在无账号、可脚本化。

* **[harry0703/MangoDisk](https://github.com/harry0703/MangoDisk)** — 跨平台的安全优先磁盘清理与空间分析工具，支持重复文件清理、应用卸载、启动项管理和系统优化，能识别开发工具与本地 AI 模型留下的缓存，适合磁盘吃紧的开发者。

  > 灵感：切「开发者磁盘治理」：专门针对构建产物、依赖缓存和本地模型文件做可视化清理，和通用清理软件差在懂开发目录结构，可按项目安全删除。

### 前端 / 设计

* **[remotion-dev/remotion](https://github.com/remotion-dev/remotion)** — 用 React 以代码方式制作视频的框架，支持批量渲染、设计系统复用和交互式编辑，也能让 agent 直接生成视频，适合需要规模化产出视频的团队和开发者。

  > 灵感：切「模板化视频生产」：为电商、教育或社媒团队做可参数化的视频模板库，把文案和数据直接渲染成片，和传统剪辑软件差在可版本化与批量。

### 数据 / 基础设施

* **[context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser)** — 用自研语言 Blood 从零写的无头浏览器，单个 26MB 文件内含 HTML、Markdown、截图以及 Playwright、Puppeteer、Selenium 和 MCP 兼容层，面向抓取与自动化场景。

  > 灵感：这是基础设施信号：轻量、无 Chromium 的浏览器内核适合嵌入 agent 与爬虫运行时，可围绕它做低资源消耗的抓取托管或 MCP 浏览器服务。

### 安全 / 隐私

* **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** — Cloudflare 开源的编码代理安全审计技能，用多阶段隔离 agent 在沙箱中复现漏洞，产出可机器读取、独立验证的结论，并能在 CI 中对比每次变更，适合需要可审计安全流程的团队。

  > 灵感：切「CI 里的安全门禁」：把审计结果做成可 diff 的基线，让 PR 只对新增风险报警，比传统 SAST 更少误报，适合卖给已有 agent 工作流的研发团队。

### Skill / 垂直工具

* **[mattpocock/skills](https://github.com/mattpocock/skills)** — 一套面向真实工程而非「氛围编程」的 agent 技能集合，强调小而可组合、不接管流程、兼容任意模型，适合想把 AI 编码代理纳入日常开发但不愿被框架绑死的工程师。

  > 灵感：可以做成「技能包市场 + 团队规范分发」：帮中小团队把资深工程师的隐性工作流固化成可版本化的技能，按项目注入，而不是再造一个重型 agent 框架。

* **[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)** — Addy Osmani 整理的生产级工程技能包，把资深工程师的流程、质量门禁和最佳实践编码成技能，并用十个斜杠命令映射开发全生命周期，适合想让 agent 稳定遵循工程规范的团队。

  > 灵感：可借「质量门禁即服务」：把技能里的检查点抽成可配置的团队规则，接入现有 CI 与代码评审，卖的是规范落地而不是又一套 agent 工具。

* **[minimaxir/hacker-news-undocumented](https://github.com/minimaxir/hacker-news-undocumented)** — 整理 Hacker News 未写入官方指南的隐藏规则与行为，包括投票、排名和社区规范的实际运作方式，适合想理解或参与 HN 生态的开发者与内容运营者。

  > 灵感：可借「社区规则知识库」：把这类隐性规范做成可查询的指南或审核辅助工具，面向社区运营和增长团队，和官方文档差在覆盖真实行为细节。

* **[MatthewPDingle/GTOpen](https://github.com/MatthewPDingle/GTOpen)** — 开源德州扑克 GTO 求解器，支持单挑翻后精确求解、多人翻前实验室、玩家画像和最大剥削，用 Rust 加零安装网页界面，适合想本地跑求解的扑克玩家和研究者。

  > 灵感：切「垂直领域求解器 + 教学」：把求解结果转成可交互的学习报告和复盘工具，面向业余玩家，和商业求解器差在开源、可本地运行与浏览器即用。

[本期 Markdown](daily/zh/2026-12-30.md)

### 往期

#### 2026 年

**12 月**：[30](daily/zh/2026-12-30.md) · [29](daily/zh/2026-12-29.md) · [28](daily/zh/2026-12-28.md) · [27](daily/zh/2026-12-27.md) · [26](daily/zh/2026-12-26.md) · [25](daily/zh/2026-12-25.md) · [24](daily/zh/2026-12-24.md) · [23](daily/zh/2026-12-23.md) · [22](daily/zh/2026-12-22.md) · [21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
