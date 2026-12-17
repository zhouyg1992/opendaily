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
## [2026.12.17 · 周四](daily/zh/2026-12-17.md)

> 今天的候选项目集中指向同一个信号：AI 正在从聊天窗口走进真实桌面和工程现场，语音加屏幕的 computer-use 客户端、给编码代理开放调试器的 IDE、以及围绕 Claude Code 沉淀的实践手册同时冒头。另一边，老牌基础设施和前端库仍在稳定迭代，说明真正的机会不在再做一个模型，而在把模型接进具体工作流的那一层。

### AI / Agent 工具

* **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** — macOS 上的语音加屏幕桌面代理，可接 OpenAI、Anthropic、Gemini 或本地模型。它边听边看边动手，把快速判断交给小模型、规划交给大模型，解决的是「说一句话就替我点完」的桌面自动化需求。

  > 灵感：适合做垂直场景的桌面代理，比如客服录单、财务对账、医疗影像调阅。差异点在于它把决策分层，小模型管即时判断，能压住延迟和成本，而不是全程调大模型。

* **[saadkamal/opensky](https://github.com/saadkamal/opensky)** — 跨 macOS、Windows、Linux 的桌面代理，支持语音或文字指令，能打开应用、指向按钮、点击滚动和输入。可接 ChatGPT、Gemini Live，也能用 Ollama 加 Whisper 完全离线运行，适合在意隐私或网络受限的用户。

  > 灵感：离线路径是它和同类产品最实在的差异。可以面向内网办公、医疗或政务终端做私有化部署版本，卖点是数据不出本机，而不是功能更多。

### AI 基础设施 / 模型

* **[QwenLM/Qwen3-VL](https://github.com/QwenLM/Qwen3-VL)** — 通义千问的视觉语言模型系列，强化了文本理解、视觉推理、长上下文、空间与视频动态理解以及代理交互能力，提供 Dense 和 MoE 两种架构与 Instruct、Thinking 版本，可从边缘部署到云端。

  > 灵感：对做文档解析、视频理解和界面操作代理的团队，这是可自部署的视觉底座。机会在于围绕它做行业微调和评测管线，而不是再训一个通用模型。

### 开发工具 / CLI

* **[Zaneris/passenger](https://github.com/Zaneris/passenger)** — 用 Avalonia 写的开源 C# 与 .NET IDE，自带 Roslyn 编辑器、调试器、热重载、CPU 与内存分析器，以及 XAML 工具。它把调试、分析和数据库操作通过 MCP 暴露给编码代理，让代理能真正看运行时状态。

  > 灵感：对 .NET 团队来说，这是把代理接进调试闭环的现成入口。可以围绕它做企业内部的代理调试插件或培训服务，切的是「代理写完代码却看不见运行时」的痛点。

### 前端 / 设计

* **[motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas)** — 用 TypeScript 生成器编写动画的库，配一个实时预览编辑器，专门做信息型矢量动画并与旁白同步。适合技术讲解视频、产品演示和需要版本管理的动画内容，解决的是设计工具难以协作和复用的问题。

  > 灵感：可以面向开发者教育和技术营销团队，做「代码即动画」的模板与托管服务。和 After Effects 的差别在于动画能进 Git、能参数化，改一条数据就能重渲染整套讲解。

* **[konvajs/konva](https://github.com/konvajs/konva)** — 基于 HTML5 Canvas 的 2D 交互图形框架，用场景图给每个图形独立的事件、拖拽、变换、动画和导出能力。常被用来做设计编辑器、白板、图表和标注工具，MIT 许可且无需授权密钥。

  > 灵感：做白板或标注类产品时，它是比自研渲染层更省事的底座。可以切「AI 生成图形后仍需人工拖拽调整」的场景，把代理输出接到可编辑画布上。

* **[motiondivision/motion](https://github.com/motiondivision/motion)** — 面向 React、JavaScript 和 Vue 的动画库，混合 JavaScript 与浏览器原生 API 引擎，支持手势、弹簧、布局过渡、滚动联动和时间线。生产可用、TypeScript 编写，并有 Motion Studio 和 AI 用法章节。

  > 灵感：它更适合作为前端体验的基础设施信号。可以围绕「AI 生成界面后补交互动效」做工具或模板，因为动效是生成式 UI 目前最容易露怯的一环。

### 数据 / 基础设施

* **[surrealdb/surrealdb](https://github.com/surrealdb/surrealdb)** — Rust 写的多模型数据库，把文档、图、关系、时序、地理和键值统一在一个引擎里，并支持全文、向量和混合检索与实时事件。还带终端用户认证，可当后端即服务用，适合实时应用和 AI 检索场景。

  > 灵感：对做 AI 应用的小团队，它省掉了向量库加关系库再加消息队列的拼装。可以切「需要图关系和向量检索同时存在」的场景，比如知识图谱问答或推荐，而不是通用 CRUD。

### 安全 / 隐私

* **[lostfnm/hotd0g](https://github.com/lostfnm/hotd0g)** — 研究者因未获苹果回应而公开的 iOS 沙箱逃逸，影响 iOS 15.0 到 27.3 RC，可读写多个 mobile 容器目录。它暴露了 Shortcuts 相关服务 siriactionsd 的 XPC 接口，对移动安全研究和终端防护都有参考价值。

  > 灵感：对做移动端 MDM 或企业安全产品的团队，这是补检测规则的现成样本。可以围绕沙箱异常访问和 Shortcuts 滥用做监控能力，而不是等苹果修完再补课。

### Skill / 垂直工具

* **[shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)** — 一份整理 Claude Code 用法的实践仓库，覆盖子代理、命令、技能、钩子和 MCP 配置，把从氛围编程到代理工程的路径写成可照抄的目录结构。适合刚把 Claude Code 引入团队的开发者。

  > 灵感：这类仓库本身就是需求信号：团队缺的是可复用的代理工程规范。可以把它做成团队内部的模板库或咨询交付物，卖点是标准化，而不是再写一份教程。

[本期 Markdown](daily/zh/2026-12-17.md)

### 往期

#### 2026 年

**12 月**：[17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
