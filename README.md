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
## [2026.12.28 · 周一](daily/zh/2026-12-28.md)

> 今天的项目集中反映了一个信号：Agent 正在从「能对话」走向「能动手」，而让它动手的关键不再是模型本身，而是把社交平台、微信、终端、桌面这些真实环境接进来的那层胶水。谁能把这层胶水做得稳、便宜、可组合，谁就握住了下一波工具链的入口。

### AI / Agent 工具

* **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** — 一个 CLI，让 Agent 直接读取和搜索 Twitter、Reddit、YouTube、GitHub、B站、小红书，不依赖官方 API、不付调用费。它解决的是 Agent 拿不到平台内容、或拿内容成本太高的问题，今天热度说明需求很真实。

  > 灵感：适合做「Agent 的数据接入层」：把多平台抓取封装成稳定接口，卖给做内容分析、竞品监控、舆情追踪的小团队。差异化不在爬虫，而在平台适配的维护速度和失败重试。

* **[thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)** — 基于微信 Linux 官方实现的开源微信客户端替代品，支持桌面、CLI、HTTP API 和 AI Agent 接入，无需运行官方微信。它解决的是自动化脚本和 Agent 无法稳定操作微信的问题。

  > 灵感：面向做私域运营、客服自动化和个人助理的开发者，提供「微信能力即 API」的底座。风险在账号合规和协议稳定性，适合先做小范围内部工具验证，而不是直接对外承诺 SLA。

* **[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)** — DeepSeek 开源的 Agent 运行框架，基于 Cordis 的「万物皆插件」架构，提供本地 Web UI。它把 Agent 的模型、工具、界面都做成可替换插件，适合想自建 Agent 运行时的团队。

  > 灵感：这是基础设施而非应用机会：围绕它的插件市场、配置托管、团队权限管理，可能比再做一个 Agent 产品更实际。注意它仍在开发者预览期，接口会破坏性变更。

### AI 基础设施 / 模型

* **[vllm-project/aibrix](https://github.com/vllm-project/aibrix)** — 面向生产环境的 Kubernetes LLM 推理控制面，对接 vLLM、SGLang、TensorRT-LLM，按引擎实时状态路由请求，支持多模型、LoRA 适配器和 KV 缓存管理。适合多副本、混合 GPU 的推理集群。

  > 灵感：这是给已有推理集群的团队用的基础设施，不适合做应用。可借的是它的路由思路：按前缀缓存和负载选 pod，做 Agent 长会话的会话亲和，比简单轮询更能压住延迟。

### 开发工具 / CLI

* **[anywhere-labs/dsh-desktop](https://github.com/anywhere-labs/dsh-desktop)** — 把 DeepSeek Harness 的本地 Web UI、Host 服务和插件系统打包成 Windows、macOS、Linux 原生桌面应用，下载即用。它解决的是 Agent 工具链安装门槛高、环境配置繁琐的问题。

  > 灵感：这是社区项目而非官方产品，说明生态已经出现「发行版」机会：为热门开源 Agent 框架做一键安装、自动更新和崩溃恢复的桌面壳，是低风险、可收费的切入点。

* **[ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI)** — DeepSeek Harness 的终端界面插件，用 Ink 和 React 写 TUI，支持鼠标交互，npm 一键安装，还提供 Windows 离线安装包。它解决的是 Agent 在终端里交互体验差的问题。

  > 灵感：这个项目本身是插件，机会在于「终端 Agent 的体验层」：把 TUI 做成可主题化、可脚本化的组件库，服务那些不想开浏览器、长期泡在终端里的开发者。

* **[89luca89/distrobox](https://github.com/89luca89/distrobox)** — 在终端里运行任意 Linux 发行版的容器工具，让软件在旧系统上也能用新版本、在新系统上也能跑旧依赖。它解决的是开发环境和宿主系统版本冲突的长期痛点。

  > 灵感：适合做「开发环境即服务」的底层：给企业提供可复现、可迁移的容器化开发环境，或给 CI 做跨发行版测试。比起重造容器运行时，做上层编排和镜像分发更有空间。

### 前端 / 设计

* **[21ar/open-ui](https://github.com/21ar/open-ui)** — 收录 500 多个应用、2400 多种真实 UI 交互的素材库，每条交互配一份 DESIGN.md 说明，供设计师和 AI Agent 参考。它解决的是「交互细节」难以被描述和复用的老问题。

  > 灵感：适合做成设计系统团队的内部知识库，或给 AI 编程工具做交互参考数据源。关键是把交互录制成可检索、可对比的结构化数据，而不是又一个截图站。

### 数据 / 基础设施

* **[google/or-tools](https://github.com/google/or-tools)** — Google 的组合优化工具集，包含 CP-SAT、线性规划求解器和装箱、覆盖、背包等算法，开源且跨语言。它解决的是排班、路径、资源分配这类「算不动」的工程问题。

  > 灵感：对创业者来说，它是把优化能力产品化的现成引擎：面向中小物流、排班、生产计划做「输入约束、输出方案」的垂直工具，难点在建模和约束翻译，不在求解器。

### Skill / 垂直工具

* **[sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills)** — 12 个 Claude Code / Codex 技能，专门写 LinkedIn 帖子、评论和回复，会去掉 AI 腔，并在发布前等人工确认。它把「内容工程」拆成可安装的技能包，面向靠 LinkedIn 获客的个人和小团队。

  > 灵感：可借的是「发布前人工确认」这个流程设计：把 Agent 的输出卡在审批环节，比追求全自动更容易被专业用户接受。同样的技能包结构可以复制到招聘、销售外联等垂直场景。

[本期 Markdown](daily/zh/2026-12-28.md)

### 往期

#### 2026 年

**12 月**：[28](daily/zh/2026-12-28.md) · [27](daily/zh/2026-12-27.md) · [26](daily/zh/2026-12-26.md) · [25](daily/zh/2026-12-25.md) · [24](daily/zh/2026-12-24.md) · [23](daily/zh/2026-12-23.md) · [22](daily/zh/2026-12-22.md) · [21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
