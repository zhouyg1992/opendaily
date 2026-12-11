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
## [2026.12.11 · 周五](daily/zh/2026-12-11.md)

> 今天的候选项目里，最明显的信号是「给 Agent 修路」：浏览器、编码运行时、推理服务、Skill 合集，都在解决 Agent 真正跑起来时的摩擦，而不是再造一个模型。另一条线是跨平台和本地优先的工具重新活跃，说明开发者对封闭生态和云端依赖的耐心在下降。

### AI / Agent 工具

* **[citrolabs/ego-lite](https://github.com/citrolabs/ego-lite)** — 一个专为 AI Agent 做网页自动化设计的浏览器，Agent 在独立 Space 里跑任务，复用你已登录的状态，不抢你的窗口。解决的是自动化脚本要重新登录、还老打断人的问题。

  > 灵感：切「让 Agent 用你现有账号干活」的场景，比如后台对账、批量填表。和 Playwright 类方案比，省掉登录态注入这一层，卖点是零配置和低 token 消耗。

* **[MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)** — MiniMax 开源的编码 Agent 运行时，带终端 TUI、无头 CLI、TS/Python SDK 和 ACP 服务，可接自家账号或自带 OpenAI、Anthropic、Gemini 密钥。

  > 灵感：适合做 CI 里的自动修复机器人或编辑器插件后端。和多模型供应商解耦是它的差异点，可以围绕「同一套 harness 换模型」做成本对比工具。

### AI 基础设施 / 模型

* **[usemoss/moss](https://github.com/usemoss/moss)** — 面向语音和长时 Agent 的低延迟 LLM 推理服务，内置检索，提供 OpenAI 兼容接口和 Python/TS SDK。解决实时对话里首字延迟和上下文检索割裂的问题。

  > 灵感：做语音客服或实时助手的团队可以直接替换现有推理层，重点验证首响应时间和缓存命中。适合作为基础设施，不建议在此之上再包一层通用 API。

* **[vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)** — vLLM 生态里做全模态模型推理的框架，覆盖图像、视频、音频生成和语音模型，新版本加入分布式双工服务和实时视频流。解决多模态模型各自一套服务栈的问题。

  > 灵感：适合已经在用 vLLM 的团队统一多模态服务入口。创业角度不在框架本身，而在其上的托管推理和按模态计费的网关。

### 开发工具 / CLI

* **[xtool-org/xtool](https://github.com/xtool-org/xtool)** — 用 SwiftPM 在 Linux、Windows、macOS 上构建和签名 iOS 应用的 Xcode 替代品，2.0 测试版加入热重载和编译 Xcode 工程。让非 Mac 环境也能进 iOS 开发。

  > 灵感：切「CI 里构建 iOS 包」或「Windows 团队做 iOS 外包」的场景。和 Mac 云主机比，省的是硬件和排队成本，适合做托管构建服务。

* **[tiann/iDroid](https://github.com/tiann/iDroid)** — 在 Android 上以普通 App 形式原生运行未修改的 iOS 系统，不用 root、不用刷机、不做 CPU 模拟，用自写 ikernel 替代 XNU，固件直接从苹果服务器下载。目前是进行中的实验。

  > 灵感：短期更像技术信号而非产品：它证明 arm64 上跨系统内核替身可行。可关注的方向是移动端测试农场和跨平台兼容层，但别急着押注可用性。

### 安全 / 隐私

* **[GitHubSecurityLab/gh-secure](https://github.com/GitHubSecurityLab/gh-secure)** — GitHub CLI 扩展，按 GitHub Security Lab 的最佳实践一键为公开仓库开启安全功能，比如密钥扫描、依赖告警和私密漏洞报告。解决开源维护者知道该开但懒得逐项配置的问题。

  > 灵感：切「开源项目安全合规体检」场景，面向刚拿到融资或要过客户安全审查的小团队。和通用扫描器比，它做的是配置落地而非漏洞发现。

### Skill / 垂直工具

* **[KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)** — 一位中文技术博主开源的自用 Agent Skills 合集，含多模型协作、目标拆解、磁盘清理、资讯查询、项目文档对齐等，遵循 Agent Skills 开放标准，40 多个 Agent 可加载。

  > 灵感：值得看的是「个人工作流打包成可分发指令集」这个形态。可以做一个 Skill 市场或团队内部 Skill 仓库，解决的是团队里 Agent 用法各写各的、无法复用。

* **[XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook)** — 一个中文 AI 副业赚钱案例合集，整理了内容引流、卖工具、做资产等思路，以及出海技术栈、独立开发者项目清单和融资常识。反映的是大量人想用 AI 变现但缺路径。

  > 灵感：内容本身不是产品，但它暴露了需求：新手需要的是可执行的下一步而不是清单。可以做带陪跑的选题验证服务，或按赛道拆解的付费社群。

* **[Solr159/JavBoss](https://github.com/Solr159/JavBoss)** — 本地视频媒体库管理工具，自动扫描目录、生成封面、抓取元数据并内置播放器，支持命令行安装和 Docker 部署。它是「垂直场景深度定制打败通用媒体库」的典型样本。

  > 灵感：可借鉴的是它的产品思路：不拼通用能力，而是把一个细分场景的刮削、命名、播放全链路做顺。同类机会在播客、课程、监控录像等未被通用工具照顾的媒体类型。

[本期 Markdown](daily/zh/2026-12-11.md)

### 往期

#### 2026 年

**12 月**：[11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
