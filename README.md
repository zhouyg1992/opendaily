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
## [2026.12.19 · 周六](daily/zh/2026-12-19.md)

> 今天的项目集中指向同一个信号：AI 能力正在从云端往下沉，落到本地硬件、个人订阅和既有工作流里。开发者不再满足于调用 API，而是想把模型、工具和权限收回到自己手里，同时让 agent 真正接入终端、代码库和内容生产链路。

### AI / Agent 工具

* **[stablyai/orca](https://github.com/stablyai/orca)** — Orca 让你用自己的 Claude Code 或 Codex 订阅跑一整队 bot，从 Slack、Linear 或手机下指令，再回到桌面端审查改动。它解决的是 agent 跑起来之后没人盯、上下文散落的问题。

  > 灵感：适合做团队级 agent 调度层的团队：把工单系统里的任务直接派给 bot，人只在 PR 审查环节介入，切的是「异步委派」而非「实时对话」场景。

### AI 基础设施 / 模型

* **[anthropics/rattle](https://github.com/anthropics/rattle)** — Rattle 是 Anthropic 发布的类 Rust 依赖类型语言研究预览，目标是端到端验证程序直到可执行字节的正确性。它明确不维护、不接受贡献，也不是安全审计过的产物。

  > 灵感：这是纯趋势信号，别当产品底座。值得关注的是「形式化验证下沉到系统语言」这个方向，做高 assurance 场景的团队可以拿它评估验证成本。

* **[Niko1221/Strata](https://github.com/Niko1221/Strata)** — Strata 是面向消费级硬件的本地推理引擎，一键安装覆盖 Windows、Linux、macOS，支持 Intel、AMD、Nvidia 和 Apple 硬件，按显存给出模型量化档位建议，无需账号。

  > 灵感：面向不想把数据交给云端的个人开发者和小团队：切「本地 coding agent 后端」这个场景，和 Ollama 类方案比的是显存档位推荐和跨厂商硬件覆盖。

### 开发工具 / CLI

* **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — Graphify 把代码库连同文档、SQL schema、配置和 PDF 解析成可查询的知识图谱，用本地确定性 AST 解析，每条边都有解释，不依赖向量库，作为 skill 接入主流编码 agent。

  > 灵感：面向中大型代码库的团队：解决 agent 跨会话丢失上下文的问题。和向量检索方案相比，它卖的是「可解释的依赖关系」，适合做代码审查和影响面分析。

### 前端 / 设计

* **[storytold/photocraft](https://github.com/storytold/photocraft)** — PhotoCraft 是用纯 Rust 从零重写的开源图片编辑器，支持图层、蒙版、调整图层、文字、矢量、笔刷和真实 PSD 文件，离线运行，定位是 Photoshop 的净室替代品。

  > 灵感：适合做设计工具迁移的团队：从 PSD 兼容切入，服务那些被订阅制绑住、又需要本地离线处理的设计与印刷场景，先做批处理而非全功能编辑。

* **[longbridge/nsh](https://github.com/longbridge/nsh)** — Native Shell 是 Longbridge 用 Rust 做的跨平台原生 UI 框架，覆盖 iOS、Android、macOS、Windows、Linux 和 Web，用 TSX 写界面、Rust 写组件，各平台渲染原生控件。

  > 灵感：适合已有 Rust 后端、想统一多端 UI 的团队：切「一套代码多端原生渲染」的场景，和 Flutter、React Native 比的是原生控件与终端渲染能力。

### 数据 / 基础设施

* **[commaai/openpilot](https://github.com/commaai/openpilot)** — openpilot 是 comma.ai 的机器人操作系统，目前为 325 款以上车型升级辅助驾驶。它把感知、控制和硬件抽象做成一套可刷写的软件栈，长期是开源车载 AI 的参照物。

  > 灵感：更适合作为趋势信号：它证明消费级硬件加开源软件能撬动封闭的汽车电子供应链。想做车载数据回传或车队管理的，可以从它的硬件适配清单切入。

* **[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)** — NoModem 用 5 美元的 ESP32-S3 把 Wi-Fi 射频当软件定义无线电，实现无 modem 芯片、无 SIM 卡的 LTE 连接，带真实 IP 和 TCP/UDP socket，还附只收式基站扫描。

  > 灵感：面向物联网与边缘设备的低成本联网方案：适合做离线部署、临时通信或教学实验。商业上更该关注它的合规边界，而不是直接做产品。

### 安全 / 隐私

* **[0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)** — HexStrike AI 是一个 MCP 服务器，让 Claude、GPT 等 agent 自主调用 150 多个安全工具做渗透测试和漏洞发现。它把 LLM 接到真实的攻防工具链上，而不只是生成报告。

  > 灵感：面向安全服务商的交付场景：把一次渗透的侦察、扫描、验证串成可审计的 agent 流程，卖的是「过程留痕」而非「自动出报告」，和纯扫描器形成差异。

### Skill / 垂直工具

* **[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** — Ponytail 是一个给编码 agent 用的 skill，让它在动手前先想「这段代码能不能不写」。作者在 Claude Code 上做了对照基准，代码量、耗时和 token 都明显下降。

  > 灵感：适合做 agent 行为治理的团队：把「少写代码」变成可度量的团队规范，切的是代码评审前的约束环节，和 lint 类工具形成互补。

[本期 Markdown](daily/zh/2026-12-19.md)

### 往期

#### 2026 年

**12 月**：[19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
