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
## [2026.12.04 · 周五](daily/zh/2026-12-04.md)

> 今天这批项目透露出一个共同信号：AI 正从「聊天窗口」下沉到具体的工作流里——有人把它塞进 3D 建模、渗透测试，有人干脆只做某个桌面客户端的增强插件。与此同时，围绕个人数据和本地工具的小而硬的需求也在回归，说明机会不一定在模型层，而在「把能力接到真实场景」的那一公里。

### AI / Agent 工具

* **[Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)** — 老牌自主 agent 项目已转向「AI 专家团队」形态：用自然语言给不同角色的专家派活，由一个协调者分派和跟进，可托管也可自托管，覆盖内容、销售、研究等重复性工作。

  > 灵感：它的价值更多是趋势信号：通用 agent 正在收敛成「角色化专家 + 编排层」。想切入的话，别再做通用平台，挑一个垂直职能把专家模板和工具链做深。

### AI 基础设施 / 模型

* **[wrong-nebula/forma](https://github.com/wrong-nebula/forma)** — 用纯 Rust 重写的无头 3D 建模引擎，体积只有 1MB 出头，提供 CLI、WASM 和 MCP 服务，让 AI agent 能直接做布尔运算、边面选择和预览渲染，替代动辄近 1GB 的 Blender 无头方案。

  > 灵感：面向做 CAD、3D 打印或游戏资产的 agent 开发者，切「agent 生成可制造几何体」这一场景；相比 bpy 脚本，声明式管道语言和默认严格的流形布尔更不容易产出坏模型。

* **[MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)** — MiniMax 发布的开放权重原生多模态 MoE 模型，总参数 2.74T、每 token 激活 66B，支持 100 万 token 上下文，强调软硬件协同设计以压榨算力效率，权重即将放出。

  > 灵感：对创业者来说这是基础设施信号而非产品：超长上下文加多模态的开源权重，会压低长文档和视频理解类应用的成本，值得提前设计依赖它的产品形态。

### 开发工具 / CLI

* **[krisgfx9/Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor)** — Windows 托盘小工具，在任务栏直接显示罗技、雷蛇、赛睿、索尼手柄和蓝牙设备的电量，不需要装各家厂商的臃肿驱动，支持便携版和命令行参数。

  > 灵感：典型的「小痛点、高留存」桌面工具。可借的是它的设备兼容层：把各家私有协议统一成一套电量读取接口，这个能力本身就能复用到外设管理类产品。

* **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** — 针对 Antigravity 2.0 客户端的原生增强插件，提供界面汉化、紧凑排版、上下文与缓存监控、会话分支和本地用量面板，通过本机调试接口挂载，不改动安装文件。

  > 灵感：说明围绕热门 AI IDE 的插件生态已经出现空档。想借势的话，可以做跨客户端的用量与成本面板，把 token、缓存命中率和费用统一呈现给团队。

### 前端 / 设计

* **[RMvdesi/obsidian-prism](https://github.com/RMvdesi/obsidian-prism)** — 同样是 Antigravity 的界面套件，但走的是视觉路线：四套明暗主题、弹簧动画、512K 上下文可视化、推理强度滑杆和像素宠物，用 WebGL2 做光学效果。

  > 灵感：它验证了一件事：重度 AI 工具用户愿意为界面体验买单。可借角度是做「AI 工作台的皮肤与可视化层」，把抽象的上下文和推理状态变成可感知的界面元素。

### 安全 / 隐私

* **[jiwoochris/artex-global](https://github.com/jiwoochris/artex-global)** — Go 后端加 Next.js 前端的 LLM 多 agent 自主渗透测试框架，默认英文并支持多语言界面与报告，定位在授权环境下的防御与检测能力建设。

  > 灵感：直接做同类产品合规风险高，更适合作为蓝队演练和检测规则生成的内部工具；可借鉴的是它把多 agent 协作和报告本地化打包成完整交付物。

* **[gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers)** — 一个 Python 脚本，代替用户向数据经纪商批量发送退出和删除请求，覆盖 GDPR、CCPA 等框架，并提供 MCP 服务端，让 agent 也能调用。

  > 灵感：作者本人就是做数据删除的从业者，说明这是真实付费需求。可切「个人数据清理订阅」：自动追踪哪些经纪商仍持有信息、生成信件并跟进回执。

[本期 Markdown](daily/zh/2026-12-04.md)

### 往期

#### 2026 年

**12 月**：[4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
