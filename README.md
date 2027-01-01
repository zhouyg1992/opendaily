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
## [2027.01.01 · 周五](daily/zh/2027-01-01.md)

> 今天的候选项目透露出一个清晰信号：开源正在从「能用」走向「可被编排」——视频编辑、语音对话、浏览器自动化、安全扫描都开始暴露协议或技能接口，让 agent 直接调用。与此同时，本地优先、端到端加密、自托管仍是用户对云服务不信任的回应。

### AI 基础设施 / 模型

* **[huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech)** — 一条命令启动的低延迟语音 agent，VAD、识别、语言模型、合成全部用开源模型替换，服务端兼容 OpenAI Realtime 协议，可完全跑在本机。

  > 灵感：做「私有化语音客服」的现成底座：把 OpenAI Realtime 客户端指向自己的机器，卖点不是模型更强，而是通话数据不出内网、没有按分钟计费。

* **[OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o)** — 原生全双工全模态 agent 模型，基于 35B-A3B MoE，能边听边看边说边思考行动，同时开放权重和 API，适合做实时交互设备。

  > 灵感：适合做硬件端的实时交互层：全双工意味着用户可随时打断，比轮次式语音方案更接近真人对话，可切陪伴设备或现场巡检助手。

* **[cloudflare/kitesurf](https://github.com/cloudflare/kitesurf)** — 跑在 Cloudflare Workers 上的实验性浏览器引擎，自己解析 HTML、执行 JS、渲染截图，不需要 Chrome 容器，并兼容 CDP 协议。

  > 灵感：这是基础设施信号而非产品：无浏览器容器的抓取能大幅压低 agent 的网页操作成本，适合做大规模页面验证或结构化抽取的服务商跟进。

### 开发工具 / CLI

* **[thtbee/nectarlink](https://github.com/thtbee/nectarlink)** — 让 Android 手机和 PC 协同工作的开源工具，覆盖通知、消息、通话、剪贴板、文件、投屏，本地优先、端到端加密、无需账号和云。

  > 灵感：对标 KDE Connect 和 Phone Link，差异在跨平台与无账号：适合做企业内网的手机电脑协同，或给不想把通知交给云厂商的用户做付费支持版。

### 前端 / 设计

* **[fournarin/claymation](https://github.com/fournarin/claymation)** — 给 three.js 用的定格黏土动画工具包，画一个形状就能变成会动的黏土角色，附带给编码 agent 的 skill，浏览器里直接出片。

  > 灵感：切儿童创作和品牌短片场景：把「描述场景就生成黏土动画」做成模板站，家长和营销团队愿意为可分享的成品链接付费，而不是为工具。

### 数据 / 基础设施

* **[bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)** — 浏览器里的间谍卫星模拟器，但数据是真的：在三维地球上追踪卫星、飞机、船只和公共摄像头，支持 FLIR 模式，开源可自部署。

  > 灵感：切 OSINT 和地理情报的展示层：把真实轨迹叠到可视化地球上，适合做航运、航空或灾害监测的订阅式看板，卖的是数据整合而非渲染。

### 安全 / 隐私

* **[KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)** — 自主 AI 渗透测试 agent，读取源码定位攻击路径，并真实执行利用来证明漏洞存在，强调「没有利用就没有报告」，可在本地命令行运行。

  > 灵感：切中小团队上线前的安全卡点：把 Shannon 接进 CI，只对改动过的 worktree 扫描，输出可复现的利用记录，替代按次收费的人工渗透测试。

* **[LayoutXML/Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check)** — 一个只读本地文件的脚本，检查 Claude Desktop 是否在用户电脑上执行过某些未明确告知的检查，不联网、不打印账号和聊天标题。

  > 灵感：这是信任信号：桌面 AI 客户端的本地行为审计会成为刚需，可做成面向企业的终端合规检查工具，输出可提交给安全团队的报告。

### Skill / 垂直工具

* **[jub0t/Concat](https://github.com/jub0t/Concat)** — 用 Rust 写的开源视频编辑器，对标 CapCut，支持 Windows、Mac、Linux 和 Android，离线优先，并内置 MCP 接口让 agent 直接操作时间线。

  > 灵感：面向短视频团队做「AI 剪辑流水线」：把 MCP 当入口，让 agent 批量完成粗剪、字幕和转场，人只做最后审片，比纯云端剪辑省掉上传等待。

* **[rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)** — 从零实现模型内部、检索管线和 agent 运行时的开源课程，542 节课覆盖多语言，还能一条命令把编码 agent 变成私人导师。

  > 灵感：面向转行者和企业内训：把课程拆成可验证的实验任务，配合 agent 自动批改，做按阶段收费的训练营，比卖视频课更有交付感。

[本期 Markdown](daily/zh/2027-01-01.md)

### 往期

#### 2027 年

**1 月**：[1](daily/zh/2027-01-01.md)

#### 2026 年

**12 月**：[31](daily/zh/2026-12-31.md) · [30](daily/zh/2026-12-30.md) · [29](daily/zh/2026-12-29.md) · [28](daily/zh/2026-12-28.md) · [27](daily/zh/2026-12-27.md) · [26](daily/zh/2026-12-26.md) · [25](daily/zh/2026-12-25.md) · [24](daily/zh/2026-12-24.md) · [23](daily/zh/2026-12-23.md) · [22](daily/zh/2026-12-22.md) · [21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
