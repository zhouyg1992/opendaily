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
## [2027.01.02 · 周六](daily/zh/2027-01-02.md)

> 今天这批项目共同指向一个信号：AI agent 的竞争正从模型能力转向本地执行与工具链。视频剪辑、像素美术、提示词管理、免费网关等 skill 类项目密集出现，说明开发者正在把 agent 从聊天框推向真实工作流；同时，轻量兼容层和自托管工具也在回应「不依赖云、数据归自己」的诉求。

### AI 基础设施 / 模型

* **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** — 把几十家 AI 提供商的免费额度聚合到一个 OpenAI 兼容端点，按配额智能路由、失败自动切换，并做缓存和提示词压缩，可直接接 Claude Code、Cursor 等客户端。

  > 灵感：机会不在网关本身，而在配额治理层：给团队做「免费额度池 + 用量看板 + 预算告警」，切的是想用免费层跑开发、又怕突然断供的独立开发者和小团队。

### 开发工具 / CLI

* **[zhinea/tinydroid](https://github.com/zhinea/tinydroid)** — 用 50MB 内存跑 Android 11 应用的兼容层，不是虚拟机，无需启动内核，支持 Windows、Linux 和浏览器，拖入 APK 即可运行。

  > 灵感：可作为 CI 里跑 Android 自动化测试的轻量运行时，或给云手机、远程调试产品做底座；和完整模拟器比，省掉的是内存和启动时间，不是功能。

* **[everettjf/PocketNT](https://github.com/everettjf/PocketNT)** — 在 Android 上以用户态 NT 内核运行未修改的 Windows 程序，ARM64 原生执行，x64 和 x86 借助 Windows 自带转译器，不需要虚拟机。

  > 灵感：先别想消费级「手机跑 Windows」，更现实的是给工业现场、老旧外设配套软件做移动端兼容方案；这类需求真实存在，但高度依赖具体软件清单。

* **[antithesishq/bombadil](https://github.com/antithesishq/bombadil)** — 面向 Web 和终端界面的属性测试工具，自主探索并验证正确性属性，在本地、CI 和 Antithesis 环境中运行，目标是更早发现更难复现的 bug。

  > 灵感：适合做「UI 回归测试即服务」：把属性测试接入设计系统或组件库的发布流程，卖给有大量表单和交互状态、但测试覆盖靠手写用例的团队。

### 前端 / 设计

* **[paper-design/shaders](https://github.com/paper-design/shaders)** — 零依赖的 canvas shader 库，可从 npm 安装，也可在 Paper 里可视化设计，导出为轻量代码用于网站背景或文字遮罩，支持动画和高度自定义。

  > 灵感：切的是设计到开发的交接：给设计团队做「shader 预设市场 + 品牌主题包」，让设计师在可视化工具里调完直接产出可用的 React 代码，减少前端还原成本。

### 数据 / 基础设施

* **[binwiederhier/ntfy](https://github.com/binwiederhier/ntfy)** — 基于 HTTP 的发布订阅通知服务，用 PUT/POST 就能把消息推到手机或桌面，无需注册，可自建实例，提供 Android 和 iOS 客户端。

  > 灵感：它更适合当基础设施信号而非创业标的：agent 和脚本需要「最后一公里」通知，围绕它做告警路由、模板和审计层，比重新造推送通道更现实。

* **[rcourtman/Pulse](https://github.com/rcourtman/Pulse)** — 自托管的实时监控告警面板，覆盖 Proxmox、PBS、Docker、Kubernetes、TrueNAS 和 vSphere，内置指标历史，无需外部数据库，能对备份失败、磁盘满、容器异常和节点离线告警。

  > 灵感：面向 homelab 和小型机房运维：把「备份是否真的成功」做成可验证的巡检报告，比通用监控更具体，也更容易被个人和小团队接受为付费托管服务。

### Skill / 垂直工具

* **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** — 给 AI agent 用的视频剪辑 skill：用自然语言描述改动，一次调用在本地用 FFmpeg 完成并校验输出，支持字幕、竖屏、去停顿、响度处理，无需云端和 API key。

  > 灵感：适合做内容团队的本地剪辑流水线：把「批量竖屏化 + 字幕 + 响度归一」包装成 agent 可调用的固定任务，切的是不想上传素材、又不想手写 FFmpeg 命令的创作者。

* **[DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels)** — 面向游戏开发的像素美术 agent skill 和 Python 工具包，生成可被引擎当作智能对象使用的像素素材，并在 Godot 中支持实时 3D 光照、天气和昼夜变化。

  > 灵感：切独立游戏美术外包的痛点：把「角色/场景像素素材 + 光照配置」做成按风格出包的服务，比通用图像生成更贴近引擎工作流，也更容易被小团队按项目付费。

* **[DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym)** — 开源自托管健身与自重训练记录应用，支持计划、日志、肌群可视化，可从 Strong、Hevy、FitNotes 导入，有 iPhone、Apple Watch 和 Android 客户端，数据存在自己的目录里。

  > 灵感：机会在「数据迁移 + 自托管」组合：给厌倦订阅制健身 App 的用户做一键迁入和家庭 NAS 部署引导，切的是隐私敏感、愿意折腾 docker compose 的那批人。

[本期 Markdown](daily/zh/2027-01-02.md)

### 往期

#### 2027 年

**1 月**：[2](daily/zh/2027-01-02.md) · [1](daily/zh/2027-01-01.md)

#### 2026 年

**12 月**：[31](daily/zh/2026-12-31.md) · [30](daily/zh/2026-12-30.md) · [29](daily/zh/2026-12-29.md) · [28](daily/zh/2026-12-28.md) · [27](daily/zh/2026-12-27.md) · [26](daily/zh/2026-12-26.md) · [25](daily/zh/2026-12-25.md) · [24](daily/zh/2026-12-24.md) · [23](daily/zh/2026-12-23.md) · [22](daily/zh/2026-12-22.md) · [21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
