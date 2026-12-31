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
## [2026.12.31 · 周四](daily/zh/2026-12-31.md)

> 今天这批项目共同指向一个变化：AI 能力正从聊天窗口下沉到具体工作流——技能包、本地渲染、额度网关、团队编排和硬件解锁，都在把模型变成可安装、可调度、可计费的生产工具。

### AI / Agent 工具

* **[obra/superpowers](https://github.com/obra/superpowers)** — 一套面向编码代理的软件开发方法论，由可组合技能和初始指令组成，让 Claude Code、Codex、Cursor 等代理按固定流程工作。它解决的是代理能力散乱、每次都要重新调教的问题。

  > 灵感：可借它的技能编排方式做垂直行业版：把一套可复用的交付流程固化下来，卖给需要稳定产出的外包团队或小型开发团队。

* **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** — 一个让编码代理少说废话的技能加本地代理，压缩回答和工具输出，同时保留原始内容可恢复。它针对的是代理长回答和冗余工具输出带来的 token 成本。

  > 灵感：成本优化是刚需：可把它做成团队级代理网关，按项目统计节省量并出账单，卖给已经在多代理上烧钱的中型研发团队。

* **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** — 一个开源代理团队管理应用，用任务管理器界面编排多个 AI 代理，内置组织架构、预算、权限和成本追踪。它解决的是代理越多越难管的问题。

  > 灵感：可借它的管理模型做垂直代理运营台：面向电商客服、内容工作室或代理机构，按团队规模收费，卖的是可审计的代理协作而非单个代理。

### AI 基础设施 / 模型

* **[shinyobjectz/raea](https://github.com/shinyobjectz/raea)** — 一个在本地 GPU 上渲染视频、动效、3D 和游戏的引擎，代理通过命令行和自带技能直接编辑，不需要云端账号。它让非专业用户用自然语言完成成片。

  > 灵感：面向中小广告主和电商团队，做按模板出片的本地工作流，卖点是不上传素材、按条计费，与云端生成工具形成隐私和成本差异。

* **[unslothai/unsloth](https://github.com/unslothai/unsloth)** — 本地运行和训练大模型与扩散模型的工具链，支持 GGUF、MLX 及多种新模型，并提供桌面应用。它把微调从云端 notebook 拉到个人电脑。

  > 灵感：可借它做面向垂直数据的本地微调服务：帮律所、医院或工厂把私有数据变成小模型，卖部署和运维，而不是卖训练框架本身。

* **[constantterm/gln](https://github.com/constantterm/gln)** — 一个用 Lean 形式化 Langlands 互反律和大黎曼猜想的项目，两天内获得大量关注。它展示的是形式化数学作为可验证知识基础设施的潜力，而非直接产品。

  > 灵感：这是趋势信号：形式化证明正在成为 AI 数学能力的评测场。可做面向研究团队的证明辅助与审校工具，切论文复现和形式化验证场景。

* **[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)** — 一个本地 AI 路由网关和代理客户端接管工具，复用各家客户端登录态，把 170 多家模型额度统一成 OpenAI 和 Anthropic 兼容接口，带多账号路由和余额报表。

  > 灵感：它暴露的是额度管理需求：可做合规的团队模型用量治理，统一配额、审计和成本分摊，服务同时用多家模型的中小公司。

### 开发工具 / CLI

* **[cursor/plugins](https://github.com/cursor/plugins)** — Cursor 官方插件规范与插件集，每个插件是独立目录加 manifest，覆盖教学、持续学习、工具集成等场景。它把编辑器扩展从 IDE 插件变成可分发的能力包。

  > 灵感：这是渠道信号而非产品：可以按插件规范做垂直能力包，比如面向某类框架的迁移或测试插件，借 Cursor 市场分发，先占品类。

### 数据 / 基础设施

* **[physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)** — 一个在驱动加载前解锁 NVIDIA 显卡 Tensor 计算和显存带宽限制的 UEFI 工具，支持 GTX 16 与 RTX 20/30/40 系列，从 U 盘启动即可生效，断电恢复。

  > 灵感：它更像硬件社区信号：说明消费级显卡的算力限制被刻意保留。可借这个思路做合规的算力检测与调优服务，服务本地推理和小型渲染工作室。

### Skill / 垂直工具

* **[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)** — 面向技术型营销人员和创始人的代理技能集，覆盖转化优化、文案、SEO、分析和增长工程，兼容 Claude Code、Codex、Cursor 等支持 Agent Skills 规范的工具。

  > 灵感：可借它做行业化技能包：把营销方法论换成跨境电商、本地生活或 B2B 销售场景，按技能订阅收费，比通用提示词更难被替代。

[本期 Markdown](daily/zh/2026-12-31.md)

### 往期

#### 2026 年

**12 月**：[31](daily/zh/2026-12-31.md) · [30](daily/zh/2026-12-30.md) · [29](daily/zh/2026-12-29.md) · [28](daily/zh/2026-12-28.md) · [27](daily/zh/2026-12-27.md) · [26](daily/zh/2026-12-26.md) · [25](daily/zh/2026-12-25.md) · [24](daily/zh/2026-12-24.md) · [23](daily/zh/2026-12-23.md) · [22](daily/zh/2026-12-22.md) · [21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
