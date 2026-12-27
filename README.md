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
## [2026.12.27 · 周日](daily/zh/2026-12-27.md)

> 今天的项目集中指向同一件事：AI 正在从聊天框走进真实工作流，代码审查、文档解析、桌面操作、音乐生成、照片编辑都开始被 agent 直接驱动；与此同时，自托管、本地优先和可审计的工程化工具重新变得重要。

### AI / Agent 工具

* **[0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)** — 一组 agent skill，把一句描述变成 2D 游戏美术：角色、动作、地图，新版还能直接生成可在浏览器里玩的完整小游戏，适配 Claude Code、Codex 等。

  > 灵感：面向独立游戏开发者和游戏 jam 参与者，切「原型期美术外包替代」；下一步可做浏览器版降低安装门槛，但别只停留在素材生成。

### AI 基础设施 / 模型

* **[opendatalab/MinerU](https://github.com/opendatalab/MinerU)** — 把复杂 PDF、扫描件和 Office 文档转成 LLM 可用的 Markdown 或结构化 JSON，保留表格、公式、图表和页码引用，适合喂给 agent 做长文档问答。

  > 灵感：做垂直文档 agent 的团队可直接把它当解析层，切合同、财报、论文这类版式复杂的场景，省掉自建 OCR 与版面分析的坑。

* **[microsoft/graphrag](https://github.com/microsoft/graphrag)** — 微软基于图结构的模块化 RAG 研究项目，用于构建面向问答的定向上下文；官方已说明进入维护模式，只做 bug 修复和依赖更新。

  > 灵感：更适合作为趋势信号而非创业底座：图增强检索的思路仍可借鉴，但新项目应评估其维护状态，别把产品架构押在不再加功能的仓库上。

* **[UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai)** — 英国 AI 安全研究所开源的 LLM 评测框架，内置 prompt 工程、工具调用、多轮对话和模型打分能力，附带 200 多个可直接运行的评测。

  > 灵感：适合做模型选型和合规审计的团队，切「上线前评测流水线」；政府机构背书让它在安全评测场景比通用 eval 库更容易被采购方接受。

### 开发工具 / CLI

* **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** — 阿里内部打磨两年的 AI 代码审查 CLI，用确定性流水线加 LLM Agent 做行级评论，内置 NPE、线程安全、XSS、SQL 注入等多语言规则，配置模型端点即可用。

  > 灵感：面向已有 CI 的中大型团队，切「增量 PR 审查」而不是全量扫描；相比纯 prompt 方案，确定性规则兜底更容易过安全评审。

* **[utmapp/UTM](https://github.com/utmapp/UTM)** — 基于 QEMU 的 iOS、macOS 和 visionOS 虚拟机宿主，支持 x86_64、ARM64 等 30 多种处理器，可在 Mac、iPhone、iPad 上跑 Windows 和 Linux。

  > 灵感：适合做移动端开发与测试环境的团队：把 UTM 当本地沙箱底座，切「在 iPad 上跑完整 Linux 开发环境」的远程开发替代场景。

### 前端 / 设计

* **[fursonek/smooth](https://github.com/fursonek/smooth)** — 用 Rust 写的 Windows 11 桌面壳，用玻璃岛浮动栏和一个可展开的胶囊替代任务栏、开始菜单、Alt+Tab 和快捷设置，不依赖浏览器引擎。

  > 灵感：面向讨厌 Windows 默认 UI 的极客用户，切「系统级 UI 替换」小众市场；原生渲染和零后台服务是它与 Electron 类壳产品的差异。

### 数据 / 基础设施

* **[Dokploy/dokploy](https://github.com/Dokploy/dokploy)** — 可自托管的 PaaS，定位 Vercel、Netlify、Heroku 的开源替代，支持从 Git 或镜像部署应用、数据库和服务器，并明确面向团队与 AI agent 管理。

  > 灵感：切「小团队自建部署平台」场景，比托管方案省成本、比裸 Docker 省运维；把 agent 作为一等部署主体是它区别于老牌 PaaS 的差异点。

### Skill / 垂直工具

* **[storytold/lightcraft](https://github.com/storytold/lightcraft)** — 纯 Rust 从零写的非破坏性照片库与 RAW 编辑器，原生支持 macOS、Windows、Linux，也能跑在浏览器里，并可通过 MCP 被 AI agent 端到端驱动。

  > 灵感：适合做摄影或图像工作流产品的团队：把 MCP 接口当作卖点，切「agent 批量修图与筛选」场景，和传统桌面修图软件形成代际差。

* **[ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)** — 本地运行的文本生成整首歌模型，基于改造的 Qwen3.5 2B 循环 Transformer 加 DiT 和音频解码器，支持 MLX、PyTorch/vLLM 和 C++，流式生成快于播放。

  > 灵感：切「本地音乐创作」而非云端生成：面向不想上传素材的独立音乐人和内容创作者，流式出歌让交互式编曲成为可能。

[本期 Markdown](daily/zh/2026-12-27.md)

### 往期

#### 2026 年

**12 月**：[27](daily/zh/2026-12-27.md) · [26](daily/zh/2026-12-26.md) · [25](daily/zh/2026-12-25.md) · [24](daily/zh/2026-12-24.md) · [23](daily/zh/2026-12-23.md) · [22](daily/zh/2026-12-22.md) · [21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
