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
## [2026.12.23 · 周三](daily/zh/2026-12-23.md)

> 今天这批项目透出一个清晰信号：开源正在从通用框架转向「把某件事做到底」的垂直工具——给编码代理装上审美、给科学家装上技能库、给桌面装上原生替代品。与此同时，围绕代理的数据供给、沙箱执行和本地隐私控制，正在成为新的基础设施层。

### AI / Agent 工具

* **[trycua/cua](https://github.com/trycua/cua)** — 让代理通过 CLI 和 MCP 操作任意桌面与浏览器的开源驱动，配套跨系统沙箱、SDK 和评测基准。解决的是「代理能看见屏幕但跑不稳」的问题，适合做桌面自动化和代理训练数据的人。

  > 灵感：可切企业内部的重复性桌面流程，比如财务对账、老系统录入。与 RPA 的差别在于用代理替代录制脚本，并能在隔离环境里并行跑。

### AI 基础设施 / 模型

* **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** — 给代理提供网页知识的抓取与检索基础设施：搜索、读取任意页面、转成 Markdown，并接入公司文件、法院记录、论文等数据源。它解决代理「读不到最新事实」的问题，是当前代理栈里的数据入口。

  > 灵感：更适合作为基础设施看：真正的机会不在再做一个爬虫，而在按行业打包数据源，比如法律或财报检索，用同一套接口卖给垂直代理产品。

* **[QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)** — 通义千问开源的语音合成模型系列，支持稳定流式生成、自由音色设计和逼真声音克隆，并提供自然语言控制。面向需要高质量中文语音的开发者，可本地或经 API 调用。

  > 灵感：可切有声书、客服回访和短视频配音等对音色一致性要求高的场景，做带音色库和批量合成的产品，比通用 TTS 接口更贴近内容团队的实际流程。

### 开发工具 / CLI

* **[grapedjuice/ytm-rs](https://github.com/grapedjuice/ytm-rs)** — 用 Rust 和 egui 重写的 YouTube Music 桌面客户端，不套 Electron，播放时内存占用约一百多兆，支持同步歌词和主题。面向嫌网页版和 Electron 客户端臃肿的桌面用户。

  > 灵感：可借的是「原生重写」路线：挑一个用户每天开、但现有客户端又慢又重的网页服务，做轻量桌面版，靠订阅或主题生态收费。

* **[rokartur/rscode](https://github.com/rokartur/rscode)** — 用 Rust 重写的 VS Code，目标是沿用原有设置、快捷键和扩展，在 macOS、Linux、Windows 上跑得更轻。它回应的是开发者对编辑器启动速度和内存占用的长期不满。

  > 灵感：更适合当趋势信号：编辑器重写本身难变现，但「兼容现有扩展生态的轻量客户端」这个思路，可以复制到浏览器插件或其他重型桌面软件上。

### 安全 / 隐私

* **[LEXUGE/robotic](https://github.com/LEXUGE/robotic)** — 一个屏蔽已知 Anthropic 来源网络的小工具，在 Hacker News 上引发高分讨论。它反映的是内容方和开发者对 AI 爬虫抓取日益敏感，属于趋势信号而非产品。

  > 灵感：适合当信号看：站点主需要的是可配置的 AI 爬虫识别与限流方案，而不是一份静态名单。做托管式爬虫治理或访问日志分析更贴近付费方。

* **[crowdsecurity/crowdsec](https://github.com/crowdsecurity/crowdsec)** — 开源入侵检测与防护、WAF 和机器人识别，支持 Linux、Windows、Docker 与 Kubernetes，并共享众包恶意 IP 名单。适合自建服务器和中小团队替代商业安全设备。

  > 灵感：可做面向中小托管商或独立开发者的托管版：把日志接入、规则调优和封禁策略打包成月费服务，省掉他们自己读日志配防火墙的功夫。

### Skill / 垂直工具

* **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** — 一套给编码代理用的「审美技能」：提供艺术方向、参考图和浏览器内自检，让代理产出的页面不再千篇一律。面向用 Cursor、Claude Code 做前端的人，补的是代理最缺的视觉判断。

  > 灵感：可做成设计评审或落地页交付服务：客户给 brief，代理出稿并自检，人只做终审。差异在于把「好看」变成可复用的检查流程，而非一次性生成。

* **[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)** — 面向科研的代理技能库，包含一百多个经过验证的技能和上百个科学数据库，覆盖生物、化学、医学与药物发现。它让任意支持 Agent Skills 标准的代理变成科研助手，适合实验室和研发团队。

  > 灵感：机会在细分学科的工作流封装：把某个实验流程或文献综述做成可安装技能包，卖给高校课题组或药企外包团队，比通用科研助手更易成交。

* **[Christ9038/Ydisks-Xianyu-Helper](https://github.com/Christ9038/Ydisks-Xianyu-Helper)** — 基于 Go 和 React 的闲鱼多账号自动发货与消息回复系统，把二手交易里最耗人的客服和交付环节自动化。面向做闲鱼店铺的个人卖家和中小商家，属于典型的平台内工具。

  > 灵感：可沿同一思路做其他平台的店铺自动化，比如小红书或抖音小店。风险在于平台规则和账号封禁，产品形态更适合本地部署加人工兜底。

[本期 Markdown](daily/zh/2026-12-23.md)

### 往期

#### 2026 年

**12 月**：[23](daily/zh/2026-12-23.md) · [22](daily/zh/2026-12-22.md) · [21](daily/zh/2026-12-21.md) · [20](daily/zh/2026-12-20.md) · [19](daily/zh/2026-12-19.md) · [18](daily/zh/2026-12-18.md) · [17](daily/zh/2026-12-17.md) · [16](daily/zh/2026-12-16.md) · [14](daily/zh/2026-12-14.md) · [13](daily/zh/2026-12-13.md) · [12](daily/zh/2026-12-12.md) · [11](daily/zh/2026-12-11.md) · [10](daily/zh/2026-12-10.md) · [9](daily/zh/2026-12-09.md) · [8](daily/zh/2026-12-08.md) · [7](daily/zh/2026-12-07.md) · [6](daily/zh/2026-12-06.md) · [5](daily/zh/2026-12-05.md) · [4](daily/zh/2026-12-04.md) · [3](daily/zh/2026-12-03.md) · [1](daily/zh/2026-12-01.md)

**11 月**：[30](daily/zh/2026-11-30.md) · [29](daily/zh/2026-11-29.md) · [28](daily/zh/2026-11-28.md) · [27](daily/zh/2026-11-27.md) · [26](daily/zh/2026-11-26.md) · [25](daily/zh/2026-11-25.md) · [24](daily/zh/2026-11-24.md) · [23](daily/zh/2026-11-23.md) · [22](daily/zh/2026-11-22.md) · [21](daily/zh/2026-11-21.md) · [20](daily/zh/2026-11-20.md) · [19](daily/zh/2026-11-19.md) · [12](daily/zh/2026-11-12.md) · [11](daily/zh/2026-11-11.md) · [10](daily/zh/2026-11-10.md) · [9](daily/zh/2026-11-09.md) · [8](daily/zh/2026-11-08.md) · [7](daily/zh/2026-11-07.md) · [6](daily/zh/2026-11-06.md) · [5](daily/zh/2026-11-05.md) · [4](daily/zh/2026-11-04.md) · [3](daily/zh/2026-11-03.md) · [2](daily/zh/2026-11-02.md) · [1](daily/zh/2026-11-01.md)

**10 月**：[31](daily/zh/2026-10-31.md) · [30](daily/zh/2026-10-30.md) · [29](daily/zh/2026-10-29.md) · [28](daily/zh/2026-10-28.md) · [27](daily/zh/2026-10-27.md) · [26](daily/zh/2026-10-26.md) · [25](daily/zh/2026-10-25.md) · [24](daily/zh/2026-10-24.md) · [23](daily/zh/2026-10-23.md) · [22](daily/zh/2026-10-22.md) · [21](daily/zh/2026-10-21.md) · [20](daily/zh/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · 每天由 GitHub Actions 自动更新 · <a href="DEVELOPMENT.md">开发说明</a></sub>
</div>
