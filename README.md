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
## [2026.12.16 · 周三](daily/zh/2026-12-16.md)

> 今天的榜单透露出一个清晰信号：围绕 AI 编程工具和订阅额度的「周边层」正在快速成形——账号切换、额度共享、技能目录、搜索记忆，都是大厂产品缝隙里长出的真实需求。同时，硬件传感器、GPU 驱动这类底层项目也在被重新审视。

### AI / Agent 工具

* **[NextAgentX/qoder-trae-workbuddy-switch](https://github.com/NextAgentX/qoder-trae-workbuddy-switch)** — 一个本地多账号工作台，把 WorkBuddy、Trae、Qoder 等国内国际版账号集中管理，支持一键切号、签到、积分到期提醒，并把额度转成兼容接口给其他工具用。

  > 灵感：切中「多账号 + 积分过期」的真实痛点。可以做成面向 AI 编程重度用户的账号管家，核心是本地存储和跨产品统一用量视图。

* **[openai/skills](https://github.com/openai/skills)** — Codex 的技能目录，把指令、脚本和资源打包成可复用的 Agent 技能，写一次到处用。仓库已标记废弃，技能机制转向插件体系，但技能打包思路仍值得研究。

  > 灵感：技能目录本身是趋势信号：可复用的 Agent 能力包会成为分发单位。适合做垂直场景的技能市场，比如面向财务、法务的专用技能包。

* **[anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** — Anthropic 官方维护的 Claude Code 插件目录，覆盖 MCP 和技能。第三方插件提交已迁移到官网，仓库本身逐步收缩为官方插件集合。

  > 灵感：官方目录正在收口，说明插件生态进入规范化阶段。对创业者而言，做插件发现、评测和推荐比做插件本身更有空间。

### AI 基础设施 / 模型

* **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** — 把 Claude、OpenAI、Gemini、Grok 等订阅统一转成 API 的中转服务，支持拼车共享额度，让本地工具像用官方接口一样调用。适合重度使用多个 AI 订阅的个人和小团队。

  > 灵感：面向多账号用户做「额度池」产品：把团队里闲置的订阅席位聚合起来，按用量分配，比各自买会员省钱。注意上游服务条款风险。

* **[xerj-org/xerj](https://github.com/xerj-org/xerj)** — 单个 Rust 二进制实现的 AI 搜索引擎和 MCP 服务，能索引代码、文档、日志和 PDF，提供全文、向量与混合检索，还兼容 Elasticsearch API，可作 Agent 记忆和 RAG 后端。

  > 灵感：适合给本地 Agent 做「记忆层」：把项目代码、文档和历史对话统一索引，替代 grep 和零散向量库。切入口是开发者本地知识检索。

* **[nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)** — 用 Rust 写的 Linux 内核 NVIDIA 驱动，覆盖 Maxwell 到 Blackwell 架构，目标是兼容 CUDA、NVML、Vulkan 和 DRM/KMS，做闭源驱动的替代品。

  > 灵感：这是基础设施级项目，短期难产品化。但它是明确的趋势信号：GPU 驱动开源化会降低 Linux 上 AI 推理和云服务的部署门槛。

### 开发工具 / CLI

* **[danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)** — 用 Rust 写的原生 Microsoft Teams 客户端，支持 Windows、Linux 和 macOS，直接登录工作账号，从本地缓存启动再通过实时连接同步，试图解决 Electron 客户端的卡顿问题。

  > 灵感：切的是「讨厌 Electron 臃肿」的办公人群。可以做轻量原生客户端套壳，但需注意它依赖 Teams Web API，随时可能失效。

### 前端 / 设计

* **[juliangarnier/anime](https://github.com/juliangarnier/anime)** — 老牌 JavaScript 动画引擎，支持 CSS、SVG、HTML、WebGL、WebGPU 和 Canvas2D，API 简洁并带可视化编辑器，近期发布 V5 带来破坏性变更。

  > 灵感：动画库本身竞争激烈，机会在配套工具：基于它的可视化时间轴编辑器、动效模板市场，或面向营销页的动效生成服务。

### 安全 / 隐私

* **[ds-kimi/keytremor](https://github.com/ds-kimi/keytremor)** — 利用 MacBook 内置加速度计和陀螺仪，以 800Hz 读取振动来推断键盘输入，附带浏览器游戏、完整评估和防御方案。研究性质强，但揭示了被忽视的硬件侧信道。

  > 灵感：面向企业安全和隐私合规：可以做成 macOS 传感器权限审计工具，检测哪些应用在无提示读取运动传感器，卖给安全团队。

### Skill / 垂直工具

* **[koush/scrypted](https://github.com/koush/scrypted)** — 高性能家庭视频集成和 NVR 平台，支持大多数摄像头，低延迟推流到 HomeKit、Google Home 和 Alexa，带智能检测，插件体系可扩展。

  > 灵感：适合做家庭安防的「本地优先」方案：围绕隐私敏感用户，把摄像头录像和 AI 检测留在本地，避开云订阅，插件化做垂直场景。

[本期 Markdown](daily/zh/2026-12-16.md)

### 往期

#### 2026 年

**12 月**：[16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
