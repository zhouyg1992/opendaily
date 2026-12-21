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
## [2026.12.21 · 周一](daily/zh/2026-12-21.md)

> 今天这批项目共同指向一个信号：AI 能力正在从云端 API 下沉到本地运行时和垂直工作流。无论是把免费模型聚合到单一端点、在消费级显卡上跑 MoE，还是让 agent 直接操作代码库和浏览器，开发者都在把「调用模型」变成「编排本地资源」。机会不在模型本身，而在让这些碎片化能力变得可调度、可观测、可交付的那层胶水。

### AI 基础设施 / 模型

* **[tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)** — 把 87 家免费 LLM 提供商的额度聚合成一个 OpenAI 兼容端点，带智能路由、自动故障转移和加密密钥管理。适合个人开发者和早期团队在预算为零时快速验证多模型应用。

  > 灵感：可以借它的「额度感知路由」思路，做面向小团队的模型网关托管服务，按用量自动切换最便宜的可用端点，解决多密钥管理和限流踩坑。

* **[google/GNM](https://github.com/google/GNM)** — Google 开源的参数化人体模型生态，从 GNM Head 起步，提供高精度 3D 人体几何与感知栈。面向计算机视觉、图形学和生成式 AI 中需要人体表示的研究者与开发者。

  > 灵感：这是基础设施型信号：人体参数化模型长期被少数商业方案把持，开源后可以围绕它做轻量级虚拟形象管线，服务直播、试衣和游戏 NPC 场景。

* **[NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)** — NVIDIA 开源的物理机器学习框架，基于 PyTorch 提供可复用的库组件和端到端训练配方，用于 CFD、PDE 等科学计算与工程仿真场景。面向科研和工业仿真团队。

  > 灵感：这是基础设施型项目，适合作为垂直仿真 SaaS 的底座：围绕特定行业（如散热、流体）封装预训练模型和模板，卖的是开箱即用的工程结果而非框架。

* **[NandhaKishorM/laya](https://github.com/NandhaKishorM/laya)** — 非自回归的 System 1 决策引擎，单次前向传播即可对任意文本做带类型的分类、打分和是非判断，支持 100 多种语言，并带校准概率和「不该决策」的诚实输出。

  > 灵感：可以切 agent 工作流里的「廉价判断层」：用它在本地做路由、过滤和置信度门控，把昂贵的大模型调用留给真正需要推理的步骤，降低延迟和成本。

* **[V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp)** — 给 llama.cpp 加的 CUDA 扩展，在显存不足时把 MoE 专家缓存到显存并让 PCIe 传输与推理重叠。让 24GB 消费级显卡也能跑 95B 级稀疏模型，面向本地推理玩家。

  > 灵感：这是趋势信号：MoE 稀疏化正在把大模型拉进消费级硬件。可以围绕它做本地推理的一键部署和调优工具，帮用户按显卡型号自动选量化与缓存策略。

### 开发工具 / CLI

* **[1jehuang/jcode](https://github.com/1jehuang/jcode)** — 用 Rust 写的高性能编码 agent 运行时，支持多个 agent 并行共享一个后台进程，面向重度多 agent 开发工作流。适合需要同时跑多个编码任务的工程师。

  > 灵感：可以借它的共享后台进程模型，做面向团队的 agent 任务调度面板，把并行编码任务、日志和产物集中管理，解决多 agent 各自为战的可观测性问题。

### 前端 / 设计

* **[azakhary/humanoit](https://github.com/azakhary/humanoit)** — 浏览器里的开源 3D 角色编辑器，支持身体与面部雕刻、发丝梳理、服装设计和动画，对标 MetaHuman、Ornatrix 和 Marvelous Designer 的组合能力。面向独立创作者和小型工作室。

  > 灵感：可以借它的浏览器端工作流，做面向独立游戏和短视频创作者的轻量角色资产市场，把编辑、导出和素材交易串起来，降低 3D 角色制作门槛。

### 数据 / 基础设施

* **[dagucloud/dagu](https://github.com/dagucloud/dagu)** — 可自托管的工作流编排器，用声明式 YAML 把脚本、SSH 命令和容器串成 DAG，单二进制、无需数据库，适合主要工作不是编排但需要可靠调度的团队。

  > 灵感：可以切「小团队内部自动化」场景，把它的 YAML 工作流和 Web UI 包装成面向运维和运营的托管服务，替代 Airflow 的重部署和 Cron 的不可观测。

### 安全 / 隐私

* **[openhackai/OpenHack](https://github.com/openhackai/OpenHack)** — 本地 AI 安全扫描器，既能审查源码、分配聚焦审查任务并挑战候选发现，也能在 Docker 沙箱里对授权 Web 应用做渗透测试并生成可复现的 PoC。面向安全工程师和小团队。

  > 灵感：可以切「上线前安全体检」这个场景，把它的源码扫描和沙箱渗透封装成 CI 里的一步，输出带 PoC 的阻断式报告，比传统 SAST 更少误报。

### Skill / 垂直工具

* **[tt-a1i/archify](https://github.com/tt-a1i/archify)** — 一个 agent skill，能把想法、文档或代码库转成可交互的独立 HTML 图表，支持十种图表类型、架构诊断和 PR 走查。面向使用 Claude Code、Codex、Cursor 的开发者。

  > 灵感：可以把它包装成代码评审和架构文档的交付物生成器，在 PR 流程里自动产出可离线分享的交互式架构图，替代手绘白板和静态截图。

[本期 Markdown](daily/zh/2026-12-21.md)

### 往期

#### 2026 年

**12 月**：[21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
