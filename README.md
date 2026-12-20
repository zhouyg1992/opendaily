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
## [2026.12.20 · 周日](daily/zh/2026-12-20.md)

> 今天这批项目共同指向一个信号：AI 能力正从云端套壳下沉到本地、终端和私有数据里，隐私、离线与自托管成为新的默认诉求；同时，围绕模型使用规则和内容权限的摩擦也在升温。

### AI / Agent 工具

* **[fastrepl/anarlog](https://github.com/fastrepl/anarlog)** — 本地优先的开源 AI 会议笔记工具，不派机器人入会，直接监听设备音频，转写可完全在本地完成，笔记存在 SQLite 中，支持自带密钥。

  > 灵感：面向对合规敏感的团队和咨询顾问，卖点是「数据不出设备」；与 Granola 的差别在于可审计、可自托管，适合做企业内部部署版。

* **[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)** — 把回测、策略研究和交易能力打包成 agent 可调用的工具集，支持 MCP 接入，让个人用户用自然语言搭建量化交易实验。

  > 灵感：适合做投教或策略研究沙盒的产品，切「不会写代码但想验证想法」的人群；与专业回测平台的差别是入口是对话而非代码，但需强调风险提示。

* **[asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks)** — 持续收集 ChatGPT、Claude、Gemini、Cursor 等主流聊天与编码产品系统提示词的仓库，按版本更新，被媒体和研究者引用。

  > 灵感：适合做 prompt 工程培训、竞品分析或 agent 行为审计的团队，把它当参考库；与零散博客不同，它按版本归档，便于追踪产品策略变化。

### AI 基础设施 / 模型

* **[JustVugg/colibri](https://github.com/JustVugg/colibri)** — 用纯 C 写的 MoE 推理引擎，把热专家放 GPU、温专家放内存、冷专家从 NVMe 流式读取，让超大开源模型跑在现有硬件上。

  > 灵感：更适合作为基础设施信号：面向想本地跑大模型但买不起多卡的个人和小团队，可与 llama.cpp 生态互补，做硬件适配或部署服务。

### 开发工具 / CLI

* **[westpoint-io/mimik](https://github.com/westpoint-io/mimik)** — 浏览器扩展加桌面应用，把点击操作自动录成带标注截图的分步指南，全程本地、无需账号，支持旁白和导出。

  > 灵感：适合做客户成功、内部培训和 SaaS 上手文档的团队，切「录一遍就出文档」场景；与截图工具加手工排版相比，省掉整理和脱敏环节。

### 数据 / 基础设施

* **[openbq-org/OpenBB](https://github.com/openbq-org/OpenBB)** — 面向分析师、量化研究员和 AI agent 的开放数据平台，把私有、授权和公开数据源统一接入，再通过 Python、Excel、MCP 和 REST 多端消费。

  > 灵感：适合做投研 copilot 或金融数据产品的团队，把它当「接一次、到处用」的数据层；与自建 ETL 的差别是同时服务人和 agent，省掉多端适配。

* **[cube-js/cube](https://github.com/cube-js/cube)** — 开源语义层，用代码统一定义指标、维度和权限，再通过 SQL、REST、GraphQL 暴露给 BI、应用和 AI agent，本身不带界面。

  > 灵感：适合做嵌入式分析或对话式 BI 的团队，把它当指标口径的唯一来源；与直接查数仓的差别是权限和口径集中管理，避免 agent 乱算。

### 安全 / 隐私

* **[CloakHQ/CloakBrowser](https://github.com/CloakHQ/CloakBrowser)** — 在 C++ 源码层修改指纹的 Chromium 分支，可直接替换 Playwright 和 Puppeteer，用于通过反爬与机器人检测，面向自动化采集和 agent 场景。

  > 灵感：适合做电商比价、公开数据采集或 QA 自动化的团队；与打补丁或注入 JS 的方案不同，它在二进制层面伪装，但需评估合规与网站条款风险。

* **[the-shop/mitnc](https://github.com/the-shop/mitnc)** — 一份 MIT 风格但明确排除 Anthropic 的许可证文本，同时保留文本与数据挖掘权利，回应模型训练方对开源内容的抓取争议。

  > 灵感：更适合作为趋势信号而非产品：内容创作者、数据集维护者和开源作者可参考其条款设计自己的授权模板，但需律师评估可执行性。

### Skill / 垂直工具

* **[ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)** — 社区维护的 Blender MCP 插件，让任意 LLM 通过提示词驱动 3D 建模、场景搭建和对象操作，把自然语言接进专业 DCC 工作流。

  > 灵感：适合做 3D 资产流水线或电商建模外包的团队，把重复建模指令沉淀成可复用提示模板；与通用 agent 的差别是直接操作场景图而非生成图片。

[本期 Markdown](daily/zh/2026-12-20.md)

### 往期

#### 2026 年

**12 月**：[20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
