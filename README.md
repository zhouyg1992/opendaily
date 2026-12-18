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
## [2026.12.18 · 周五](daily/zh/2026-12-18.md)

> 今天这批项目透露出一个信号：AI 能力正在被封装成可安装的技能包和运行时，而不再只是模型本身。从给编码代理用的动效技能、内容分发技能，到把执行循环、沙箱和审批做成基础设施的 harness，开发者开始为代理生态做配套。同时，一批老牌基础设施和桌面工具仍在持续迭代，说明稳定交付的工程价值没有退潮。

### AI / Agent 工具

* **[truefoundry/trueforge](https://github.com/truefoundry/trueforge)** — 开源的代理运行时，负责模型调用、MCP 工具、技能、沙箱、审批、上下文和会话状态，并以聊天界面、HTTP API 和可嵌入 UI 三种方式暴露。它解决的是「搭代理容易、跑好代理难」。

  > 灵感：面向要把代理塞进自家产品的团队。与其自建会话持久化和工具沙箱，不如把它当运行时层，差异在于审批和沙箱是一等公民，而非事后补丁。

* **[google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)** — 谷歌官方维护的 Gemini API 与 SDK 技能库，用轻量方式给代理补充模型自身不知道的信息，比如 SDK 变更、最佳实践和新的交互模式，弥补训练截止带来的知识缺口。

  > 灵感：这是一个趋势信号：厂商开始把文档做成代理可读的技能。做开发者工具的人可以照此把自家 API 的变更日志和踩坑经验打包成技能，直接进入用户的代理上下文。

### AI 基础设施 / 模型

* **[MemPalace/mempalace](https://github.com/MemPalace/mempalace)** — 本地优先的 AI 记忆系统，逐字存储、后端可插拔，在 LongMemEval 上拿到较高的召回成绩且不调用外部 API。它解决的是代理会话过期、上下文丢失这类实际痛点。

  > 灵感：面向自建代理的个人开发者和隐私敏感场景。差异在于数据不出本机，可以围绕「给编码代理做长期记忆」做托管或团队共享版本，而不是再做一个通用向量库。

* **[Wan-Video/Wan2.1](https://github.com/Wan-Video/Wan2.1)** — 开源视频生成模型套件，覆盖多个尺寸，其中 1.3B 文生视频模型只需约 8GB 显存，能在消费级显卡上跑。它把高质量视频生成的门槛从数据中心拉到了个人设备。

  > 灵感：适合做本地化视频生成的工具层。切入点不是再训模型，而是围绕消费级显卡做推理封装、批量出片和素材管理，服务不想付云端按次计费的小团队。

### 开发工具 / CLI

* **[FortoGraphy/prism-download-manager](https://github.com/FortoGraphy/prism-download-manager)** — 跨平台开源下载管理器，支持最多 32 路并发、浏览器接管、视频与 MP3 抓取、种子下载和崩溃安全续传，无广告、无账号、无遥测，定位是 IDM 的开源替代。

  > 灵感：适合做面向普通用户的桌面工具。可借的角度是把「下载」做成代理和 CLI 可调用的能力，比如让 AI 代理直接抓取模型权重或数据集，而不是只服务人手点击。

* **[Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go)** — 在 x86 Windows 上运行带 GPU 加速的 macOS 虚拟机的桌面启动器，把运行时安装、系统下载和虚拟机创建收进一个窗口，Metal 图形通过 Vulkan 走 Windows 独显。目前处于早期开发阶段。

  > 灵感：适合需要 macOS 环境做 iOS 构建或跨平台测试的 Windows 开发者。可借的角度是把「环境准备」做成开箱即用的一键流程，和手工配置 QEMU 相比门槛低得多。

### 前端 / 设计

* **[emilkowalski/sonner](https://github.com/emilkowalski/sonner)** — React 的 toast 通知组件，以有主见的设计和交互细节著称，还提供了让代理帮忙接入和答疑的技能。它解决的是前端通知这种高频但容易做丑做乱的小问题。

  > 灵感：适合做设计系统或组件分发的人。可借的角度是给组件库配一个代理技能，让 AI 直接完成安装和用法问答，比翻文档更快，也更容易被代理生态收录。

### 数据 / 基础设施

* **[seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs)** — 分布式存储系统，同一套集群同时提供 S3 对象存储、POSIX 文件系统、带 Iceberg REST Catalog 的湖仓表和向量桶，主打数十亿文件的 O(1) 磁盘访问与横向扩容。

  > 灵感：这是基础设施而非产品机会。值得关注的是它把向量桶和湖仓表做进同一套存储，做 AI 数据管道的团队可以用它替代对象存储加独立向量库的组合。

### Skill / 垂直工具

* **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** — 给编码代理用的动效设计技能包，代理根据发布、演示或产品更新的简报写脚本、做动画、配乐并检查导出，最终交付成片和可修改的代码。它把视频制作从专业软件里搬进了代理工作流。

  > 灵感：适合做独立开发者和小团队的产品发布物料。切入点是把「发布视频」变成一次代理调用，和传统剪辑工具相比，差别在于产物自带源码，改文案不用重剪。

* **[yikart/AiToEarn](https://github.com/yikart/AiToEarn)** — 面向一人公司和创作者的内容营销代理，覆盖抖音、小红书、B 站到 TikTok、YouTube、X 等平台的创作、分发与互动，通过技能包接入 Codex、豆包等助手，需要 MCP 与 OAuth 授权才能调用发布能力。

  > 灵感：适合做多平台内容代运营的小团队。真正值钱的是账号授权和发布链路，而不是写稿；可以只切「一次授权、多平台定时发布」这一段，避开内容生成的红海。

[本期 Markdown](daily/zh/2026-12-18.md)

### 往期

#### 2026 年

**12 月**：[18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
