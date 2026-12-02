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
## [2026.12.03 · 周四](daily/zh/2026-12-03.md)

> 今天这批项目透露出一个共同信号：AI 正从通用对话快速下沉到具体场景，游戏、系统优化、开发工具都在被重新定义。与此同时，围绕 AI 工作流的配套工具开始出现，说明用户不再满足于能用，而是追求好用和可控。

### AI / Agent 工具

* **[nexu-io/opengame](https://github.com/nexu-io/opengame)** — OpenGame 是一个开源的超级游戏智能体，把 Claude Code、DeepSeek 等编码代理变成 Unity/Unreal 游戏工作室，支持从创意到 3D 游戏或小游戏的一站式生成，并可发布到多个平台。

  > 灵感：适合独立游戏开发者或小团队快速验证玩法原型，切入点在于把游戏开发流程封装成代理可调用的技能，与现有代码助手相比更垂直。

* **[babygoton/WorkDaddy](https://github.com/babygoton/WorkDaddy)** — WorkDaddy 是 WorkBuddy 和 CodeBuddy 桌面端的增强助手，支持多账号独立备份、跨账号会话迁移、免打扰模式让 AI 无人值守跑长任务，所有数据留在本机。

  > 灵感：面向重度使用 AI 编码助手的开发者，切入点是解决多账号管理和长任务无人值守的痛点。与官方客户端相比，它提供了更灵活的控制和本地化数据管理。

### AI 基础设施 / 模型

* **[alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)** — llm.asm 用纯 x86-64 汇编实现了 Qwen3-0.6B 推理、裸机启动 OS 和 Mini-GPT 训练器，零依赖，展示了在极端资源约束下运行 AI 的可能性。

  > 灵感：更适合作为技术探索和趋势信号，而非直接产品化。可借鉴其思路，面向嵌入式或边缘设备提供超轻量推理方案，但需评估实际性能和维护成本。

* **[openai/CLIP](https://github.com/openai/CLIP)** — CLIP 是 OpenAI 提出的对比语言-图像预训练模型，能够根据图像预测最相关的文本片段，具备零样本能力，是多模态应用的基础模型之一。

  > 灵感：作为基础设施，CLIP 适合作为图像搜索、内容审核等应用的底层组件。创业者可基于其零样本能力快速构建垂直场景的多模态检索工具。

### 开发工具 / CLI

* **[ProjectLeonida/mandy](https://github.com/ProjectLeonida/mandy)** — Mandy 是 Leonida 项目的延续，旨在让 Xbox 版 GTA VI 在 Windows PC 上运行，通过重新实现系统软件和翻译图形程序，让玩家用自己的游戏副本体验。

  > 灵感：对于游戏移植和兼容层开发者，这是一个研究主机游戏在 PC 上运行的技术案例。但需注意法律风险，不适合直接作为商业产品。

* **[jhaizhou-ops/S2Arm](https://github.com/jhaizhou-ops/S2Arm)** — S2Arm 通过静态重编译将 Switch 游戏代码转为 ARM64，并直接调用 Metal，让用户自己的游戏在 iPhone、iPad 和 Mac 上原生运行。

  > 灵感：面向拥有 Switch 游戏并希望在苹果设备上玩的用户，切入点是提供免越狱的原生运行方案。与模拟器相比，性能更接近原生，但兼容性和法律风险需关注。

* **[oxc-project/tsrs](https://github.com/oxc-project/tsrs)** — tsrs 是 TypeScript 7 类型检查器的 Rust 移植版，旨在提供 drop-in 替代，目标 100% 兼容，同时大幅降低内存占用并提升类型检查速度。

  > 灵感：面向大型 TypeScript 项目团队，切入点是提供更快的类型检查工具。与官方编译器相比，它在性能和内存上有优势，适合集成到 CI 流程中。

* **[micromatch/picomatch](https://github.com/micromatch/picomatch)** — picomatch 是一个快速、准确的 JavaScript glob 匹配器，无依赖，支持标准及扩展 Bash glob 特性，被众多知名项目使用。

  > 灵感：作为基础库，它适合需要文件匹配功能的工具开发者。创业者可基于它构建更上层的文件管理或构建工具，但直接产品化空间有限。

### 安全 / 隐私

* **[Eynnzerr/TelemetryCleaner](https://github.com/Eynnzerr/TelemetryCleaner)** — TelemetryCleaner 基于 Shizuku 免 Root 检测并卸载国产安卓固件中运营商预置的隐私数据收集模块，解决用户无法常规禁用的问题。

  > 灵感：面向注重隐私的安卓用户，切入点是提供一键检测和清理运营商遥测组件的工具。与通用清理软件相比，它更聚焦于系统级预装模块。

### Skill / 垂直工具

* **[datawhalechina/llm-universe](https://github.com/datawhalechina/llm-universe)** — llm-universe 是面向小白开发者的大模型应用开发教程，涵盖 API 调用、知识库搭建、RAG 应用构建等，帮助初学者快速入门 LLM 开发。

  > 灵感：适合作为教育产品或企业内训的素材，切入点是提供体系化的 LLM 开发课程。与零散教程相比，它更注重完整项目实战。

[本期 Markdown](daily/zh/2026-12-03.md)

### 往期

#### 2026 年

**12 月**：[3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
