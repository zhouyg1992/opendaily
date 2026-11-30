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
## [2026.11.30 · 周一](daily/zh/2026-11-30.md)

> 今天这批项目透露出一个清晰信号：AI 编码工具正在从单个 CLI 走向「多工具协同 + 统一管理」，围绕 Claude Code、Codex、Gemini CLI 的编排、切换、增强层密集出现；同时，老牌框架和教程仍在被持续翻新，说明基础设施与学习需求并未饱和。

### AI / Agent 工具

* **[awslabs/cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator)** — 在隔离的 tmux 会话里启动 Claude Code、Kiro、Codex 等多个编码 CLI，由一个 supervisor 把任务分派给专职 agent 并行或串行执行。它解决的是「多个编码 CLI 各干各的、无法协同」的问题，是当前多智能体落地最务实的一种形态。

  > 灵感：面向已同时使用多个编码 CLI 的团队，做任务看板与结果汇总层，比自研 agent 框架更轻。差异点在于复用各家原生认证与能力，不重造模型调用。

* **[michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude)** — 把 Lauren Tan 的 Cursor 技能栈移植到 Claude Code、Codex、Copilot 等多种 agent harness，并跟踪上游更新。它反映出一个新需求：agent 工作流正跨工具标准化，用户不想被单一 harness 绑定。

  > 灵感：机会在「跨 harness 的技能包分发与版本管理」：谁能让同一套工作流在多个 CLI 上行为一致，谁就掌握入口。适合做技能市场或团队规范托管。

### AI 基础设施 / 模型

* **[pytorch/torchtitan](https://github.com/pytorch/torchtitan)** — PyTorch 原生的大规模生成式模型训练平台，一个可读代码库覆盖预训练、监督微调到强化学习，组合 FSDP、张量、流水线、上下文和专家并行。它降低了研究团队复现大规模训练的门槛，属于基础设施信号。

  > 灵感：更适合作为基础设施看待：围绕它做并行策略调优、训练配方版本管理和成本估算工具，服务自建训练集群的中小团队，而非直接做应用。

### 开发工具 / CLI

* **[google-antigravity/antigravity-cli](https://github.com/google-antigravity/antigravity-cli)** — 把 Antigravity 智能体的多步推理、多文件编辑和工具调用搬进终端，面向习惯键盘操作和远程 SSH 的开发者。它代表 Google 把编码智能体从 IDE 下沉到命令行的路线，值得看它如何定义终端智能体的交互标准。

  > 灵感：适合做「终端智能体周边」：会话持久化、审计日志、团队共享配置。切远程开发场景，和 IDE 插件路线差异化在低资源占用和可脚本化。

* **[SaladDay/cc-switch-cli](https://github.com/SaladDay/cc-switch-cli)** — 用交互式 TUI 或可脚本化 CLI 统一管理 Claude Code、Codex、Gemini、OpenCode 等多个编码助手的配置与切换，支持 WebDAV 同步。它切中的是开发者同时维护多套 AI 编码工具配置时的重复劳动。

  > 灵感：可延伸为团队级「AI 工具配置中心」：统一密钥、模型路由、权限模板，再下发到每个成员。和单机配置工具相比，卖点在合规与集中治理。

* **[trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA)** — 基于 Rust 的 Xbox Series 兼容层，针对 NVIDIA RTX 显卡调优，支持 DLSS 与帧生成，并带 F1 设置菜单和 F3 状态面板。它由多个仓库合并而来，展示了个人开发者在主机模拟与图形兼容领域的快速整合能力。

  > 灵感：属于趋势信号而非创业标的：说明主机兼容层正被社区快速工程化。可关注其配置与日志体系，作为游戏兼容性测试或调优工具的设计参考。

### 前端 / 设计

* **[visgl/deck.gl](https://github.com/visgl/deck.gl)** — 基于 WebGL2/WebGPU 的高性能大规模数据可视化框架，通过组合图层和视图快速呈现地理与抽象数据。它长期是地理空间与大数据可视化的默认选项，今天仍值得看是因为 WebGPU 支持正在打开新的性能空间。

  > 灵感：可切「面向业务人员的可视化搭建」：把 deck.gl 图层封装成低代码组件，服务物流、城市、能源等有海量坐标数据的行业。差异在性能而非图表种类。

* **[solidjs/solid](https://github.com/solidjs/solid)** — 用编译期把 JSX 转成真实 DOM 操作、以细粒度响应式更新的前端库，组件函数只在挂载时运行一次。它代表「无虚拟 DOM」路线在性能敏感场景的持续竞争力，适合关注前端底层演进的读者。

  > 灵感：对创业者而言更适合作为技术选型信号：在需要极致交互性能的产品里，Solid 可替代 React 降低运行时开销。可做迁移工具或组件库适配层。

### Skill / 垂直工具

* **[croffasia/itsaplan](https://github.com/croffasia/itsaplan)** — 开源自托管的 Linear/Plane 替代品，把 AI agent 当作项目成员分配 issue、设定角色和权限，与人在同一看板上协作。它把「agent 参与项目管理」从概念做成了可日常使用的工具，值得关注其权限模型。

  > 灵感：面向想引入 agent 但担心失控的小团队，可切「agent 操作审计与回滚」这一层。与纯 issue tracker 的差别在于把 agent 当同事而非插件。

* **[xiaolai/the-craft-of-selfteaching](https://github.com/xiaolai/the-craft-of-selfteaching)** — 李笑来的《自学是门手艺》，用 Jupyter Notebook 讲如何以编程为入口建立自学能力，并配有校对与练习机制。它长期被翻出，说明在 AI 时代「如何学习」反而成了更稀缺的能力，而非信息本身。

  > 灵感：可借其「证明你真的读过」的练习设计，做面向 AI 学习者的能力认证或陪练产品。差异点是把学习过程变成可验证产出，而非课程播放。

[本期 Markdown](daily/zh/2026-11-30.md)

### 往期

#### 2026 年

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
