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
## [2026.12.10 · 周四](daily/zh/2026-12-10.md)

> 今天这批项目透露出一个清晰信号：AI 正在从对话框走进具体的工作现场——手机屏幕、代码仓库、游戏场景、桌面本机。与之配套的是一批降低使用门槛、压缩成本的基础设施，以及围绕真实需求组织信息的聚合工具。对想创业的人来说，机会不在再造一个通用 agent，而在把 AI 塞进某个具体流程的缝隙里。

### AI / Agent 工具

* **[google/artemis](https://github.com/google/artemis)** — Google 开源的 Artemis 把自然语言指令变成可靠的 Android 自动化操作，能跨应用跑完整流程并抓取日志，还提供 MCP 接口给编码助手调用。它解决的是移动端测试和重复操作没人愿意手点的问题。

  > 灵感：适合做移动 QA 的团队：把回归测试用例直接写成自然语言，交给 Artemis 在真机上跑。与 Appium 这类脚本方案相比，维护成本低得多，但要注意它依赖视觉定位，界面大改时需重跑校准。

* **[PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)** — 一个桌面端本地 AI 工作室，把聊天、图像、视频和编码 agent 装进同一个应用，Windows 和 Linux 可用，不需要 Docker、终端或云账号。它服务的正是想用 AI 但不想折腾环境的那批人。

  > 灵感：可以借鉴它的打包思路：把模型下载、推理、界面全部收进一个安装包，面向非技术用户做垂直版本，比如本地文档处理或隐私敏感的行业工具。与云端方案比，卖点是数据不出机器。

* **[apify/apify-mcp-server](https://github.com/apify/apify-mcp-server)** — Apify 官方 MCP 服务把数千个现成爬虫和自动化工具接到 agent 上，覆盖社媒、搜索引擎、地图和电商站点，并按任务只加载需要的工具。它解决的是 agent 拿不到实时网页数据的问题。

  > 灵感：做线索挖掘或竞品监控的产品可以直接接这个服务，省掉自建爬虫和反爬维护。真正的壁垒在数据清洗和行业模板，而不是抓取本身，建议把精力放在把原始数据变成可决策的报表上。

* **[HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything)** — 港大团队做的项目，把想学的内容变成可交互的游戏，玩家在决策和即时反馈中掌握概念，还提供游戏生成和游戏中心。它把强化学习环境从研究玩具推向教育场景。

  > 灵感：适合做职业培训或语言学习的团队：不必自研引擎，直接用它生成场景化练习。与视频课程比，优势在可重复试错，但要先解决内容质量审核和学科适配的问题。

### AI 基础设施 / 模型

* **[hindsightai/hindsight](https://github.com/hindsightai/hindsight)** — Hindsight 是一个让 agent 越用越聪明的记忆系统，重点不在回放对话历史，而在从长期交互中提炼可复用的经验。它针对 RAG 和知识图谱在长期记忆任务上的短板做了重新设计。

  > 灵感：对做垂直 agent 的团队，可以把它当作记忆层直接接入，省掉自研检索和摘要的功夫。差异化在于记忆的沉淀方式而非召回速度，适合客服、陪伴类需要跨会话积累的场景。

### 开发工具 / CLI

* **[ahmedkhaleel2004/gitdiagram](https://github.com/ahmedkhaleel2004/gitdiagram)** — 把任意 GitHub 仓库地址里的 hub 换成 diagram，就能得到交互式架构图，现在还支持生成一分钟讲解视频，并提供 MCP 接口让 agent 读取。它解决的是接手陌生代码库时无从下手的问题。

  > 灵感：适合做代码交接和新人 onboarding 场景：把架构图嵌入内部文档或 PR 流程。与通用代码问答工具相比，它输出的是结构而非答案，对需要快速判断能否复用某个开源库的人更有用。

* **[google/anneal](https://github.com/google/anneal)** — Anneal 用 Lean 4 为 Rust 程序做形式化验证，要求给出程序、规格和证明三样东西，然后产出人类可读的验证凭证，说明哪些被证明、哪些是假设、哪些不成立。它把验证推进到 unsafe Rust 和内存安全之外。

  > 灵感：目前是 alpha 阶段，更适合作为趋势信号而非创业底座。真正可切入的是围绕它的工程服务：帮区块链、嵌入式等对正确性敏感的团队写规格和证明，按项目收费。

* **[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)** — 一个针对 Google Antigravity 的本地 MCP 插件，通过批量合并搜索、符号大纲和多文件编辑，把对话轮次、token 配额和上传流量都压下来，且不改客户端二进制。它回应的是编码 agent 用起来又慢又贵的问题。

  > 灵感：思路可迁移到其他编码助手：做一层本地上下文压缩代理，按会话注入工作区快照。面向重度使用 agent 的团队按席位收费，卖点是账单下降而非功能增加。

### 前端 / 设计

* **[slint-ui/slint](https://github.com/slint-ui/slint)** — Slint 是一个声明式 GUI 工具包，用 .slint 标记语言写界面，业务逻辑可用 Rust、C++、JavaScript 或 Python，从桌面、移动一路覆盖到嵌入式 Linux 和单片机。它解决的是嵌入式设备上做现代界面太难的问题。

  > 灵感：面向做工业面板、车载或智能家居硬件的团队，可以用它替代 Qt 做轻量界面。真正的商业空间在配套的设计工具和组件库，而不是框架本身，适合做垂直行业的 UI 模板生意。

### Skill / 垂直工具

* **[ZiChuanLan/freebie-radar](https://github.com/ZiChuanLan/freebie-radar)** — 资源雷达从上百个源定时采集福利、好价、拼车和开源资讯，先用规则初筛，再用 AI 语义定级过滤假福利，最后按兴趣频道分流推送到 Telegram。它解决的是信息过载下只想看真东西的需求。

  > 灵感：这套采集、过滤、分发的流水线可以复用到任何垂直信息领域，比如政策补贴、行业招标或学术会议。关键差异在 AI 二审的判定标准，把它做成可配置的行业规则就是产品。

[本期 Markdown](daily/zh/2026-12-10.md)

### 往期

#### 2026 年

**12 月**：[10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
