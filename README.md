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
## [2026.11.29 · 周日](daily/zh/2026-11-29.md)

> 今天这批项目共同指向一个信号：AI 正在从「聊天」走向「动手做事」，而且越来越强调本地运行、证据可查和真实文件操作。无论是安全测试、办公套件还是个人助理，都在把模型能力封装成可验证、可嵌入的工作流，而不是又一个对话框。

### AI / Agent 工具

* **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** — MROffice 是开源 AI 办公套件，在浏览器里提供文档、表格、演示、PDF 和代码编辑器，Copilot 能直接编辑真实的 Word、Excel、PPT 文件，还提供 MCP 服务器让 Claude、Cursor 等外部代理操作文件。适合想嵌入办公能力的产品团队。

  > 灵感：可以基于它的 MCP 服务器做垂直场景的文档自动化，比如合同审阅或财务报表生成，把编辑器当基础设施，卖的是行业模板和工作流。

* **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** — Linger 是一个完全运行在个人电脑上的开源个人代理，通过模型与 harness 协同设计，让 125B 模型在 12GB 显存的消费级设备上运行。它强调记忆、主动执行和数据不出设备，适合在意隐私又想要代理体验的用户。

  > 灵感：本地代理的瓶颈不在模型而在 harness，可以针对特定人群做垂直版本，比如律师或研究者的本地资料助理，卖的是领域记忆和主动提醒逻辑。

### 开发工具 / CLI

* **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** — fast-anything 反其道而行：不重写整个应用，只找出运行时最慢的 5% 函数，让编码代理把它们移植到 Rust，并用真实录制的调用证明行为一致，再逐个替换。适合被性能问题困扰但不敢大改的团队。

  > 灵感：可以把它包装成「性能保险」服务：先扫描出热点函数和预估收益，再按函数收费移植，让客户看到每一步都可回滚，降低决策门槛。

* **[antonpictures/youtube-punisher](https://github.com/antonpictures/youtube-punisher)** — YouTube Punisher 用最朴素的办法对抗广告：检测到广告播放就自动刷新页面并保留播放进度，绕开 YouTube 的反广告拦截检测。它反映了用户对广告拦截失效的普遍不满，技术上只是一个浏览器扩展。

  > 灵感：单点工具难成生意，但「反检测」本身是需求信号：可以做成通用的页面状态恢复层，服务那些被反爬或反拦截机制误伤的正常用户。

### 前端 / 设计

* **[expo/exact](https://github.com/expo/exact)** — Exact 是 Expo 推出的全平台应用框架，用 Rust 构建，主打「代理原生」和高性能，覆盖 Web、iOS、macOS、Android、Linux，并明确拒绝跨平台框架的最低公分母路线。适合关注下一代应用架构的开发者。

  > 灵感：现在更像趋势信号而非创业底座：可以围绕它做代理生成原生界面的模板市场或调试工具，但先别押注生产迁移，观察生态成熟度。

### 数据 / 基础设施

* **[hieunc229/mailflare](https://github.com/hieunc229/mailflare)** — Mailflare 是自托管的 Google Workspace 替代品，提供自定义域名邮箱、日历、云盘、预约和内置 AI 代理，可部署到 Cloudflare、Docker 或 Vercel。适合想摆脱大厂订阅、又需要团队协作的小型组织。

  > 灵感：机会不在替代 Workspace，而在为特定行业做预配置版本，比如给独立开发者或律所打包域名、邮件路由和合规归档，按部署收服务费。

* **[wealthfolio/wealthfolio](https://github.com/wealthfolio/wealthfolio)** — Wealthfolio 是一个本地优先的个人理财追踪器，覆盖投资、净资产、支出和模拟，数据存在本机，无需账号，提供桌面、移动和 Docker 版本。适合不愿把资产数据交给云服务的人。

  > 灵感：本地优先理财工具的缺口在数据导入和税务报告，可以做一个跨券商对账单解析加本地税务估算的插件，按年订阅，直接补上它最费手的环节。

### 安全 / 隐私

* **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** — ARTEX 是一个自托管、模型无关的自主渗透测试系统，用多智能体架构让规划者拆解目标、执行者调用真实工具，每个发现都绑定到资产和 HTTP 流量证据。适合安全团队和漏洞赏金猎人，把重复的侦察和验证流程自动化。

  > 灵感：可以借它的「证据链」思路做面向中小企业的合规扫描服务：不卖工具，卖可审计的测试报告，按次收费，避开与大型扫描器的正面竞争。

* **[Autumn-27/ScopeSentry](https://github.com/Autumn-27/ScopeSentry)** — ScopeSentry 是分布式网络空间测绘工具，集子域名枚举、端口扫描、敏感信息发现、漏洞扫描、目录扫描和页面监控于一体，通过多节点自由调度扫描任务。适合需要持续监控资产暴露面的安全团队。

  > 灵感：分布式节点是它的差异点，可以面向中小企业做「资产暴露面订阅」：定期扫描并只推送新增风险，按资产数量计费，替代一次性渗透测试。

### Skill / 垂直工具

* **[mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts)** — 这是一个免费的 Claude 技能，用 three.js 和 Remotion 在本地渲染 55 到 70 秒的竖屏动画故事短片，2D 角色配 3D 场景，完全不依赖 AI 视频生成器。适合想做短视频但不想付生成费用的创作者。

  > 灵感：可以把它做成面向本地商家的短视频代运营模板：固定叙事结构加可替换素材，按条收费，卖的是脚本和品牌适配，而不是渲染技术。

[本期 Markdown](daily/zh/2026-11-29.md)

### 往期

#### 2026 年

**11 月**：[29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
