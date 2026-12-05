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
## [2026.12.05 · 周六](daily/zh/2026-12-05.md)

> 今天这批项目透露出一个共同信号：AI 正在从「会聊天」转向「会动手」——控制浏览器、跑渗透测试、写冷邮件、渲染视频、驱动 App 测试。与此同时，一批把 AI 能力封装成「技能」和「基础设施」的项目在升温，说明真正的机会不在于再做一个模型，而在于把模型接到具体工作流上，并解决可信、可复现、可审计的问题。

### AI / Agent 工具

* **[ethanplusai/sellbird](https://github.com/ethanplusai/sellbird)** — 开源的外呼平台，跑在你自己的 Claude 或 ChatGPT 订阅上：找目标公司、找决策人、验证邮箱、写个性化冷邮件、发送并处理回复，默认人工确认后才发出。

  > 灵感：面向做 B2B 获客的小团队和个人销售：机会不在重做工具，而在把「找线索到跟进」的流程打包成可交付的服务或行业模板，信任和合规是差异点。

### AI 基础设施 / 模型

* **[PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)** — 老牌 OCR 工具包，现在定位为把 PDF 和图片转成 LLM 可用的结构化数据，支持上百种语言，被多个 RAG 和 Agent 项目当作底层依赖。

  > 灵感：这是基础设施，不是创业点子本身。真正的切口在它之上：针对合同、发票、病历等特定文档类型做解析加校验的垂直管线，价值在于后处理和结构化准确率。

* **[Tencent/WeKnora](https://github.com/Tencent/WeKnora)** — 腾讯开源的企业知识平台，把散落的文档变成可查询的 RAG、能多步推理的 agent，以及自我维护的 Wiki，三者共享同一套知识库。

  > 灵感：适合做企业内部知识管理的场景：相比通用 RAG 框架，它的差异是把检索、推理和知识沉淀串成闭环。可切入的是有大量历史文档但缺乏整理的中型企业。

### 开发工具 / CLI

* **[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — 把 Chrome DevTools 的能力通过 MCP 暴露给编码 agent，让 AI 能控制并检查真实浏览器，做自动化、深度调试和性能分析。它解决的是 agent 只能看代码、看不到运行时的盲区。

  > 灵感：面向做浏览器自动化和前端调试的团队：这是基础设施型项目，机会不在重做它，而在基于它做垂直场景，比如性能回归报告或可复现的 bug 复现流程。

* **[dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes)** — 用代码渲染视频的框架，主打为 AI agent 优化的迭代速度和实时预览，声称渲染速度远超 Remotion。它面向的是想让 agent 帮忙做视频、又受不了慢速渲染的人。

  > 灵感：适合做程序化视频生成的产品：把「写代码出视频」包装成面向运营和内容团队的模板工作流，差异点在渲染速度和 agent 友好的反馈循环。

* **[e2e-inc/e2e](https://github.com/e2e-inc/e2e)** — 新一代端到端测试框架，可以用自然语言描述目标让 agent 驱动应用，同时保留精确的定位器和断言，且关键测试套件可以完全不调用模型，保证 CI 结果稳定。

  > 灵感：面向 QA 和前端团队：它解决的是 AI 测试「不可复现」的信任问题。机会在于把自然语言写测试和确定性回归结合，卖给对 CI 稳定性敏感的团队。

### 前端 / 设计

* **[margelo/nitro-ui](https://github.com/margelo/nitro-ui)** — 用 React 和 TypeScript 构建原生 iOS 和 Android 应用，直接渲染真实 UIKit 和 Android 视图，并通过类型化绑定调用 Swift 和 Kotlin。它挑战的是 React Native 的桥接模型。

  > 灵感：面向移动端团队：这是基础设施层的新选项，短期机会不在替代 RN，而在为迁移团队提供工具链、组件库和迁移辅助，生态空白就是切入点。

### 数据 / 基础设施

* **[project-zot/zot](https://github.com/project-zot/zot)** — 一个生产就绪、厂商中立的 OCI 原生容器镜像与制品仓库，纯按 OCI 分发规范实现，可横向扩展，适合自建镜像仓库替代托管服务。

  > 灵感：面向有合规或成本压力的基础设施团队：这是基础设施型项目，机会在于围绕它做企业级运维、审计和镜像安全扫描的配套，而不是重做 registry。

### 安全 / 隐私

* **[usestrix/strix](https://github.com/usestrix/strix)** — 开源的 AI 渗透测试工具，用自主 agent 动态运行应用、发现漏洞并用真实 PoC 验证，还能接进 CI，在每个 PR 上自动扫描并拦截不安全代码。

  > 灵感：适合做「安全左移」的团队：把渗透测试从季度外包变成 PR 级门禁。可切入的场景是中小团队买不起安全服务，需要低成本、可复现的自动化审计。

### Skill / 垂直工具

* **[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — 一个给 AI 编码助手用的设计技能包，让 Claude、Cursor、Copilot 在生成界面时遵循专业的 UI/UX 规范，而不是产出一眼假的模板页面。它解决的是「AI 会写代码但不懂设计」这个高频痛点。

  > 灵感：面向独立开发者和小团队：把设计规范做成可安装的技能，按行业或组件库切分版本，比通用提示词更可落地。差异在于它卖的是审美约束，不是代码生成。

[本期 Markdown](daily/zh/2026-12-05.md)

### 往期

#### 2026 年

**12 月**：[5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
