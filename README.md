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
## [2026.12.06 · 周日](daily/zh/2026-12-06.md)

> 今天这批项目透露出一个信号：AI 正在从模型层下沉到具体工作流，无论是让编程助手说人话、用代码生成产品视频，还是把密钥和证书统一管起来，都是在解决「最后一公里」的体验和信任问题。同时，基础设施项目依然活跃，说明自托管和私有化部署的需求没有退潮。

### AI / Agent 工具

* **[datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)** — 这是一个从零开始构建 AI Native Agent 的系统性教程，强调原理和动手实践，区别于流程驱动的低代码 Agent 平台。它解决的是开发者想深入理解 Agent 架构却缺乏系统材料的问题。

  > 灵感：可以基于教程内容做配套的实战工作坊或代码审查服务，面向想从「用 Agent」转向「造 Agent」的开发者。和视频课程相比，它的优势是开源、可迭代、贴近真实代码。

### AI 基础设施 / 模型

* **[karpathy/autoresearch](https://github.com/karpathy/autoresearch)** — 这是 Karpathy 发起的一个实验项目，让 AI Agent 在单 GPU 上自动运行 nanochat 训练研究，并记录整个过程。它更像一个趋势信号：AI 开始接管小规模模型训练的实验循环。

  > 灵感：适合作为「自动实验管理」的参考架构，比如把训练日志、超参搜索和结果对比自动化。不建议直接产品化，但可以借鉴它的 Agent 编排思路做垂直领域的实验助手。

* **[ollama/ollama](https://github.com/ollama/ollama)** — Ollama 让本地或云端运行开源模型变得简单，现在支持 Kimi、GLM、DeepSeek 等新模型，并能直接接入 Claude Code、Codex 等编程工具。它解决的是模型部署和工具链对接的碎片化问题。

  > 灵感：可以围绕「本地模型 + 编程助手」做一键配置和团队共享模型库，切中隐私敏感的开发团队。和直接调用 API 相比，它的优势是数据不出本地、模型可替换。

### 数据 / 基础设施

* **[hydra-db/hydradb](https://github.com/hydra-db/hydradb)** — HydraDB 是一个构建在对象存储上的分布式图数据库，用 Rust 编写，支持 OpenCypher 和 Neo4j 兼容协议。它把 S3 作为唯一真实来源，计算节点只保留缓存，适合需要弹性伸缩的图分析场景。

  > 灵感：可以面向「图数据上云」做托管服务，切中不想运维图数据库但需要图查询的团队。和传统图数据库相比，它的存储成本更低、扩缩容更简单。

* **[juanfont/headscale](https://github.com/juanfont/headscale)** — Headscale 是 Tailscale 控制服务器的开源自托管实现，让团队在不依赖第三方服务的情况下搭建基于 WireGuard 的覆盖网络。它解决的是对网络控制权和数据隐私有要求的自托管需求。

  > 灵感：可以围绕「自托管组网」做托管运维服务或一键部署方案，切中中小团队和家庭实验室用户。和 Tailscale 官方服务相比，它的优势是完全可控、无供应商锁定。

### 安全 / 隐私

* **[Infisical/infisical](https://github.com/Infisical/infisical)** — Infisical 是一个开源的安全基础设施平台，把密钥、证书、特权访问和 AI Agent 访问统一管理。它解决的是多环境、多工具下凭证散落的问题，尤其适合开始引入 AI Agent 的团队。

  > 灵感：可以围绕「AI Agent 的权限边界」做轻量审计和临时凭证分发，切中小团队的安全合规场景。和传统密钥管理相比，它把 Agent 当作一等公民来管理。

* **[donutbrowser/donutbrowser](https://github.com/donutbrowser/donutbrowser)** — Donut Browser 是一个开源反检测浏览器，每个配置文件都有独立指纹、Cookie 和代理，基于 Chromium 分支在引擎层设置指纹。它解决的是多账号运营时被网站关联封禁的问题。

  > 灵感：可以面向跨境电商或社媒运营团队做合规的多账号管理工具，强调指纹隔离和自动化接口。和浏览器插件方案相比，它的优势是引擎级隔离、更难被检测。

* **[openssh/openssh-portable](https://github.com/openssh/openssh-portable)** — 这是 OpenSSH 的可移植版本，是 SSH 协议最主流的实现，支撑着绝大多数远程登录和文件传输。它今天出现在 HN 热榜，更多是安全社区对基础协议演进的持续关注。

  > 灵感：更适合作为基础设施和趋势信号来看，而不是创业切入点。可以关注其密钥管理、证书认证相关的周边工具机会，比如面向中小团队的 SSH 访问审计。

### Skill / 垂直工具

* **[ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)** — 这是一个给编程助手用的技能，强制它先给答案、再给步骤，避免把关键信息埋在长篇解释里。它解决的是开发者读 AI 输出时的认知负担，尤其适合需要快速决策的调试场景。

  > 灵感：可以把它做成团队级的输出规范模板，或者嵌入到 IDE 插件里，按任务类型自动切换回答风格。和通用 prompt 相比，它的价值在于把「可读性」变成可复用的约束。

* **[Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)** — 这是一个让 Claude Code 或 Codex 根据你的产品截图和文案，用 Remotion 代码生成可编辑产品宣传视频的技能。它不靠生成模型，而是用代码绘制每一帧，保证画面清晰、品牌一致。

  > 灵感：适合独立开发者或小团队做产品发布视频，可以切「代码即视频」的模板市场，或者做成 CI 流程里自动生成更新日志视频的插件。和传统视频生成工具相比，它的优势是输出可编辑、可版本控制。

[本期 Markdown](daily/zh/2026-12-06.md)

### 往期

#### 2026 年

**12 月**：[6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
