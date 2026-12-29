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
## [2026.12.29 · 周二](daily/zh/2026-12-29.md)

> 今天的项目把「让 AI 真正操作真实设备与真实软件」推到了台前：从云端真机、反检测浏览器到本地会话界面，同时一批用 Rust 重写的老牌桌面工具也在抢「快、轻、可自托管」的位置。机会不在再做一个通用 agent 框架，而在把某个具体工作流端到端接管。

### AI / Agent 工具

* **[lusor-ai/lusor](https://github.com/lusor-ai/lusor)** — 让 Claude、Cursor 等 agent 直接操作云端真实 iPhone 和 Android 手机，而不是模拟器。解决的是移动端自动化只能测自己编译的 App、拿不到真实登录态和用户数据的问题。

  > 灵感：适合做移动端 QA 外包或竞品监控：按设备小时计费，卖「真机上的确定性脚本 + 兜底 agent」，比自建机房更轻。

### AI 基础设施 / 模型

* **[OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)** — VoxCPM2 是免 tokenizer 的多语言 TTS，直接生成连续语音表示，支持 30 种语言、音色设计和可控克隆，输出 48kHz 音频。适合做有声内容和配音的团队自部署。

  > 灵感：切有声书和短视频配音：把「音色设计 + 克隆」包装成按角色管理的配音工作台，比通用 TTS API 更贴近内容生产流程。

### 开发工具 / CLI

* **[agegr/pi-web](https://github.com/agegr/pi-web)** — 给 pi coding agent 的本地浏览器界面，复用同一套配置和会话文件，可浏览、恢复、分支对话，查看上下文用量和成本。解决终端里 agent 会话难管理的问题。

  > 灵感：面向重度使用 coding agent 的团队：做团队级会话归档与成本看板，把本地会话文件变成可检索的工程知识库。

* **[anomalyco/bloodshot](https://github.com/anomalyco/bloodshot)** — 用代码写电影的开源工作室，把 3D 建模、路径追踪、模拟、二维动效、合成、剪辑和混音放进一个代码库。目前 0.1.0，接口还会大改。

  > 灵感：更适合当趋势信号：程序化视频生产正在从脚本拼装走向统一运行时，做模板化片头或数据可视化视频的团队可以提前押注。

* **[Koimsurai/Arke](https://github.com/Koimsurai/Arke)** — 用 Rust 和 GPUI 写的 Windows 文件管理器，GPU 渲染、单个小 exe，主打不卡顿。针对的是资源管理器在大目录和网络盘上频繁假死的老问题。

  > 灵感：切开发者和运维的「大目录浏览」场景：做可脚本化的文件操作层，把批量重命名、校验和对比做成命令，而非再拼界面。

* **[ZIDAN44/mailcraft](https://github.com/ZIDAN44/mailcraft)** — 纯 Rust 的本地优先邮件客户端，复刻 Outlook 三栏加功能区的操作习惯，支持 IMAP、JMAP、Exchange 和 .pst/.ost 导入，可离线使用。

  > 灵感：面向必须用 Exchange 又想要本地数据控制权的企业：做邮件归档与合规检索，卖「本地副本 + 审计导出」，而不是卖客户端本身。

### 数据 / 基础设施

* **[2hjaito/davish](https://github.com/2hjaito/davish)** — 轻量 SSH 客户端，用类操作系统界面把终端、文件、服务、Docker、日志、cron、nginx 和端口集中管理，服务端无需安装任何东西，只依赖 sshd 和 SFTP。

  > 灵感：面向中小团队和 homelab 用户：做「无 agent 的服务器巡检」，把多台机器的服务状态汇总成一份可分享的健康报告。

### 安全 / 隐私

* **[yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser)** — 基于修补版 Chromium 的开源反检测指纹浏览器，每个窗口独立指纹、Cookie 和代理，同时充当 Claude Code、Playwright 等 agent 的隔离浏览器环境。

  > 灵感：面向需要多账号运营又怕被风控的跨境卖家和投放团队：卖「隔离环境 + 合规审计日志」，而不是卖绕过检测本身。

### Skill / 垂直工具

* **[Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill)** — 十一个 Claude skill 覆盖 YouTube 频道运营：按钩子公式写脚本并打分、标题与封面联合校验、从留存数据定位流失秒数、生成剪辑决策表。

  > 灵感：适合做面向创作者的「频道体检」服务：把留存分析和标题封面配对做成可交付报告，按频道订阅收费，而非卖提示词。

* **[nilres/OpenECraft](https://github.com/nilres/OpenECraft)** — Rust 写的开源电气 CAE 编辑器，覆盖原理图、实时报表和 3D 面板布局，桌面与浏览器同源，还带命令行和 MCP server 供脚本与 AI agent 调用。

  > 灵感：切中小型电气成套厂的报价环节：把原理图直接生成物料清单和报价单，替代 EPLAN 授权费，先做导出而不是全功能替代。

[本期 Markdown](daily/zh/2026-12-29.md)

### 往期

#### 2026 年

**12 月**：[29](daily/zh/2026-12-29.md) · [28](daily/zh/2026-12-28.md) · [27](daily/zh/2026-12-27.md) · [26](daily/zh/2026-12-26.md) · [25](daily/zh/2026-12-25.md) · [24](daily/zh/2026-12-24.md) · [23](daily/zh/2026-12-23.md) · [22](daily/zh/2026-12-22.md) · [21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
