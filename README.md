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
## [2026.12.26 · 周六](daily/zh/2026-12-26.md)

> 今天这批项目共同指向一个信号：AI 应用的竞争重心正从模型能力转向运行时基础设施——沙箱、网关、可观测性、长时任务编排和跨端交互。开发者不再满足于调用 API，而是要求可控、可测、可恢复的工程底座。

### AI / Agent 工具

* **[yetone/alma](https://github.com/yetone/alma)** — 跨 macOS、Windows、Linux、iOS 和 Android 的 AI Agent 客户端，把 Claude Code、Codex 等终端 Agent 显示为聊天，标出哪个在等你回复，并支持从手机接管。内置自己的 Agent、技能、MCP 和浏览器。

  > 灵感：面向同时跑多个编码 Agent 的开发者。切「离开工位后的审批」场景：Agent 卡在确认步骤时推到手机，人不在电脑前也能放行或打断，减少任务空转。

* **[future-agi/omega](https://github.com/future-agi/omega)** — 面向长时运行、可自我改进的自主 Agent 与 Agent 团队的开源 TypeScript 框架。它针对跨小时或跨天、需要崩溃恢复和跨会话记忆的任务设计，而非单次请求响应。

  > 灵感：面向需要跑持续任务的自动化产品。切「长流程值守」场景：用它做需要数小时推进的调研或运维任务，重点利用其崩溃恢复和会话记忆，而不是再套一层简单循环。

### AI 基础设施 / 模型

* **[pydantic/monty](https://github.com/pydantic/monty)** — 用 Rust 写的安全 Python 沙箱，专为运行 AI 生成的代码设计，省去容器沙箱的延迟与成本。启动不到 1 毫秒，默认无文件系统、环境变量和网络，只通过显式传入的函数与挂载点访问宿主。

  > 灵感：面向需要执行 LLM 生成代码的 Agent 平台或低代码产品。切「代码解释器」场景：用它替代远程容器池，把单次执行延迟从秒级压到毫秒级，同时把权限面收窄到显式白名单。

* **[future-agi/future-agi](https://github.com/future-agi/future-agi)** — 开源自托管的一体化 LLM 与 Agent 评估平台，覆盖追踪、评测、仿真、数据集、网关和护栏。它把 Agent 的线上轨迹转成可复现的评测，再反馈到改进循环，适合需要持续验证效果的团队。

  > 灵感：面向已上线 Agent 但缺少回归测试的团队。切「发布前仿真」场景：用它的模拟与数据集能力，在改动提示词或模型前先跑一遍历史失败用例，避免线上效果回退。

* **[BerriAI/litellm](https://github.com/BerriAI/litellm)** — 开源 AI 网关，用统一的 OpenAI 格式调用 100 多家模型供应商，支持成本追踪、护栏、负载均衡和日志。Rust 核心加 Python SDK，可自托管，已成为多模型接入的事实标准。

  > 灵感：面向需要管理多供应商账单和配额的企业平台团队。切「成本归因」场景：在网关层按团队和项目打标，把模型调用成本拆到具体业务线，而不是月底对一张总账单。

* **[apple-aiml-research/ml-sharp](https://github.com/apple-aiml-research/ml-sharp)** — 苹果研究团队的单图三维视图合成方法，用一次前向网络回归出场景的 3D 高斯表示，在普通 GPU 上不到一秒生成可自由视角浏览的逼真画面。

  > 灵感：面向电商和房产展示类产品。切「单张照片转可旋转展示」场景：用户上传一张商品或房间照片即可得到可拖动视角的 3D 预览，比全景拍摄门槛低得多。

* **[nv-tlabs/kimodo](https://github.com/nv-tlabs/kimodo)** — 英伟达实验室的运动扩散模型，基于 700 小时商用友好的光学动捕数据训练，可通过文本提示和关键帧、末端位置、2D 路径等约束生成高质量人体与机器人 3D 运动。

  > 灵感：面向游戏动画和机器人仿真团队。切「文本到动作草稿」场景：先用它生成带约束的候选动作，再交给动画师精修，替代从零手 K 关键帧的流程。

### 开发工具 / CLI

* **[zerodha/kite-cli](https://github.com/zerodha/kite-cli)** — Zerodha Kite 的官方命令行与全屏终端工作区，可实时查看行情、分析图表和期权链、管理持仓并下单，支持脚本调用，下单前默认预览请求。

  > 灵感：面向印度市场的量化交易者和自动化脚本作者。切「终端内盯盘与脚本下单」场景：把行情监控和条件触发写进 shell 脚本，不必依赖网页端手动操作。

### 前端 / 设计

* **[thesysdev/openui](https://github.com/thesysdev/openui)** — 生成式 UI 的开放标准与全栈框架，围绕一种流式优先的紧凑语言构建，提供 React、Vue、Svelte、SwiftUI 等运行时，并能把同一输出渲染成 Slack、Teams、Discord 等渠道的原生消息。

  > 灵感：面向做 AI 助手界面的产品团队。切「跨渠道输出」场景：让模型生成的界面描述一次编写，同时落到网页聊天和 IM 机器人，省掉为每个渠道重写渲染层。

### Skill / 垂直工具

* **[affaan-m/ECC](https://github.com/affaan-m/ECC)** — 面向 Claude Code、Codex、Cursor 等 Agent 的性能优化系统，提供技能、本能、记忆、安全和研究优先的开发流程。它把分散的提示词与配置沉淀成可复用的 Agent 能力层。

  > 灵感：面向重度使用编码 Agent 的团队。切「团队级 Agent 配置」场景：把个人调好的技能和记忆打包成统一插件分发，减少每个成员各自摸索提示词的成本。

[本期 Markdown](daily/zh/2026-12-26.md)

### 往期

#### 2026 年

**12 月**：[26](daily/zh/2026-12-26.md) · [25](daily/zh/2026-12-25.md) · [24](daily/zh/2026-12-24.md) · [23](daily/zh/2026-12-23.md) · [22](daily/zh/2026-12-22.md) · [21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
