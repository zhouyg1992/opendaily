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
## [2026.12.13 · 周日](daily/zh/2026-12-13.md)

> 今天这批项目透露出一个清晰的信号：围绕 AI 编程的成本与模型选择权，正在从模型厂商手里往使用者这边转移。有人在做 token 账单的压缩，有人在做跨厂商的本地网关，有人把工程经验沉淀成可复用的技能包。同时，一批老牌基础设施项目重新被翻出来，说明大家在给 AI 热潮补底层功课。

### AI / Agent 工具

* **[MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI)** — 可完全离线运行的 Python agent 框架，主打受监管行业。新推的私有 AI 模式让每个任务先经过自建模型测试，质量下滑就自动回退，全程留痕供审计。

  > 灵感：面向银行、保险、医院的合规采购：卖的不是框架而是可审计的交接机制与留痕报告。与通用 agent 框架相比，它把监管证据当成一等公民。

### AI 基础设施 / 模型

* **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** — 微软研究院出品的黑盒成本控制层，不改动 agent 本身，而是在常用仓库上学习经验来压低编码 agent 的 token 开销。在 SWE-Bench 上五种 agent 与模型组合平均降本 18% 到 31%，且全部 30 个仓库组合都更便宜。

  > 灵感：适合做成企业内部的 agent 成本看板与策略层：按团队、按仓库给出降本建议，而不是卖工具本身。差异点在于它不绑定模型，能横跨多家 agent 产品。

* **[lidge-jun/opencodex](https://github.com/lidge-jun/opencodex)** — 本地统一网关，让 Codex CLI、Claude Code、Claude Desktop 等工具可以接任意模型，包括 Gemini、DeepSeek、Ollama。解决的是开发者被单一模型厂商锁死、切换成本高的问题。

  > 灵感：切入点是企业里的模型合规与预算管理：统一出口、统一审计、按项目分配额度。和各家自带网关相比，它的价值在于同时覆盖多个互不兼容的编码客户端。

* **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** — 自托管的 AI 网关，兼容 OpenAI、Claude、Gemini 接口，提供模型路由、访问控制、用量统计与成本核算。适合需要把授权模型能力共享给团队、又不想每个客户端单独配置的组织。

  > 灵感：机会在托管版与行业模板：给没有运维能力的小团队提供开箱即用的私有网关，附带计费与配额。与云厂商网关的差别是数据留在自己手里。

* **[baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG)** — 百度的多模态模型，用约 0.5B 激活参数把任意图片重绘成结构化、可编辑的 SVG。针对的是复杂图像生成完整 SVG 动辄上万 token、大模型又慢又贵的长上下文难题。

  > 灵感：适合切入设计交付链路：把位图 logo、图标、插画批量转成可编辑矢量，卖给设计团队和品牌资产管理方。小激活参数意味着可以本地部署。

### 开发工具 / CLI

* **[Lemxy/WinRust](https://github.com/Lemxy/WinRust)** — 用 Rust 重写 Windows 外壳，包括任务栏、文件管理器、NTFS 搜索、任务管理器和磁盘清理，一个安装程序搞定。宣称文件夹打开 60 毫秒、全盘搜索 45 毫秒。

  > 灵感：可借的是性能敏感型系统工具的替换生意：先做单一痛点模块，比如全盘搜索，再逐步扩展。注意它未签名且会关闭系统搜索，信任成本是最大门槛。

* **[jart/cosmopolitan](https://github.com/jart/cosmopolitan)** — 让 C/C++ 变成一次构建到处运行的 libc，输出的可执行文件能原生跑在 Linux、macOS、Windows、多个 BSD 甚至 BIOS 上，不需要解释器或虚拟机。今天在 Hacker News 上重新引发讨论。

  > 灵感：更适合作为基础设施与趋势信号：分发二进制工具时省掉多平台构建矩阵。创业方向可以围绕它的打包与签名工具链，而不是重做 libc 本身。

### 数据 / 基础设施

* **[siderolabs/talos](https://github.com/siderolabs/talos)** — 为 Kubernetes 打造的现代 Linux 发行版，不可变、最小化、无 shell 无交互控制台，所有系统管理走 API 和 mTLS。适合追求可预测性和低攻击面的集群运维。

  > 灵感：适合作为基础设施选型而非创业标的。若要借势，可做围绕它的托管运维、升级编排或合规审计服务，卖给自建集群但缺专职运维的团队。

### 安全 / 隐私

* **[sundowndev/phoneinfoga](https://github.com/sundowndev/phoneinfoga)** — 电话号码信息收集框架，先拿到国家、区号、运营商、线路类型，再用多种扫描器尝试定位 VoIP 提供商或识别机主。项目稳定但已停止维护。

  > 灵感：维护空缺本身就是机会：把扫描器更新、结果结构化、加上合规留痕，做成面向反欺诈与尽职调查团队的调查工作台，而不是给个人用的开源脚本。

### Skill / 垂直工具

* **[EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)** — 面向 AI 编码 agent 的技能插件，包含 39 个技能，把工作组织成头脑风暴、计划、构建、评审、沉淀经验的循环，让每次改动留下的知识能被下一次改动读到。支持 14 种 agent 宿主。

  > 灵感：可借的角度是把团队隐性工程规范产品化：不做通用技能包，而是按行业或技术栈定制一套，卖给需要统一 agent 产出质量的中型研发团队。

[本期 Markdown](daily/zh/2026-12-13.md)

### 往期

#### 2026 年

**12 月**：[13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
