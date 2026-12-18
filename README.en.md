<div align="center">
  <img src="assets/logo.svg?v=3" alt="OpenDaily" width="300">
  <br>
  <p>Ten open-source projects worth a look, every day — for people looking for their next idea.</p>
  <p><a href="daily/en/"><strong>All issues →</strong></a></p>
  <p><a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a></p>
  <p><a href="README.md">中文</a></p>
</div>

---

<!-- DIGEST:START -->
## [Dec 18, 2026 · Fri](daily/en/2026-12-18.md)

> A clear pattern today: AI capability is being packaged as installable skills and runtimes rather than raw models. From motion-design skills for coding agents to content-publishing skills and harnesses that own the execution loop, developers are building the plumbing around agents.

### AI / Agents

* **[truefoundry/trueforge](https://github.com/truefoundry/trueforge)** — An open-source agent runtime that owns model calls, MCP tools, skills, sandboxing, approvals, context and session state, exposed as a chat UI, an HTTP API and an embeddable UI SDK.

  > Angle: Target teams embedding agents into their own products. Instead of rebuilding session persistence and tool sandboxes, treat this as the runtime layer,

* **[google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)** — Google's official skill library for the Gemini API and SDK, adding lightweight context so agents know things the model cannot, such as SDK changes,

  > Angle: Read it as a signal: vendors are shipping docs as agent-readable skills. Tool builders can package their own changelogs and gotchas the same way and land…

### AI Infrastructure / Models

* **[MemPalace/mempalace](https://github.com/MemPalace/mempalace)** — A local-first AI memory system with verbatim storage and pluggable backends, scoring well on LongMemEval without external API calls.

  > Angle: For self-hosting developers and privacy-sensitive setups. The difference is data never leaves the machine,

* **[Wan-Video/Wan2.1](https://github.com/Wan-Video/Wan2.1)** — An open suite of video generation models, with a 1.3B text-to-video variant needing roughly 8GB of VRAM, putting capable generation on consumer GPUs rather than data-center…

  > Angle: A tooling layer for local video generation. Skip training models and wrap inference, batch rendering and asset management around consumer GPUs for teams…

### Developer Tools / CLI

* **[FortoGraphy/prism-download-manager](https://github.com/FortoGraphy/prism-download-manager)** — A cross-platform open-source download manager with up to 32 parallel connections, browser takeover, video and MP3 grabbing, torrents and crash-safe resume,

  > Angle: A play for consumer desktop software. The angle worth borrowing is exposing downloads to agents and CLIs,

* **[Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go)** — A Windows desktop launcher for GPU-accelerated macOS VMs on x86, folding runtime install, OS download and VM creation into one window,

  > Angle: For Windows developers who need macOS for iOS builds or cross-platform testing. The lesson is packaging environment setup as a one-click flow,

### Frontend / Design

* **[emilkowalski/sonner](https://github.com/emilkowalski/sonner)** — An opinionated React toast component known for its interaction details, now shipping a skill that lets an agent handle setup and answer usage questions.

  > Angle: For people building design systems or component distribution. Pairing a component library with an agent skill for install and Q&A beats reading docs and gets…

### Data / Infrastructure

* **[seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs)** — A distributed storage system serving S3 object storage, a POSIX filesystem, lakehouse tables with an Iceberg REST catalog and vector buckets from one cluster,

  > Angle: Infrastructure rather than a product play. The notable part is vector buckets and lakehouse tables sharing one store,

### Vertical Tools / Skills

* **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** — A motion-design skill for coding agents: hand it a launch or feature-demo brief and it writes the script, animates artwork, cuts to music and checks the export,

  > Angle: Aim at solo founders and small teams shipping launch assets. The wedge is turning a release video into one agent call,

* **[yikart/AiToEarn](https://github.com/yikart/AiToEarn)** — A content-marketing agent for solo operators and creators, covering creation, distribution and engagement across Douyin, Xiaohongshu, Bilibili, TikTok, YouTube and X,

  > Angle: Aim at small teams running multi-platform accounts. The durable value is account authorization and publishing plumbing, not copywriting,

[This issue (Markdown)](daily/en/2026-12-18.md)

### Archive

#### 2026

**Dec**：[18](daily/en/2026-12-18.md) · [17](daily/en/2026-12-17.md) · [16](daily/en/2026-12-16.md) · [14](daily/en/2026-12-14.md) · [13](daily/en/2026-12-13.md) · [12](daily/en/2026-12-12.md) · [11](daily/en/2026-12-11.md) · [10](daily/en/2026-12-10.md) · [9](daily/en/2026-12-09.md) · [8](daily/en/2026-12-08.md) · [7](daily/en/2026-12-07.md) · [6](daily/en/2026-12-06.md) · [5](daily/en/2026-12-05.md) · [4](daily/en/2026-12-04.md) · [3](daily/en/2026-12-03.md) · [1](daily/en/2026-12-01.md)

**Nov**：[30](daily/en/2026-11-30.md) · [29](daily/en/2026-11-29.md) · [28](daily/en/2026-11-28.md) · [27](daily/en/2026-11-27.md) · [26](daily/en/2026-11-26.md) · [25](daily/en/2026-11-25.md) · [24](daily/en/2026-11-24.md) · [23](daily/en/2026-11-23.md) · [22](daily/en/2026-11-22.md) · [21](daily/en/2026-11-21.md) · [20](daily/en/2026-11-20.md) · [19](daily/en/2026-11-19.md) · [12](daily/en/2026-11-12.md) · [11](daily/en/2026-11-11.md) · [10](daily/en/2026-11-10.md) · [9](daily/en/2026-11-09.md) · [8](daily/en/2026-11-08.md) · [7](daily/en/2026-11-07.md) · [6](daily/en/2026-11-06.md) · [5](daily/en/2026-11-05.md) · [4](daily/en/2026-11-04.md) · [3](daily/en/2026-11-03.md) · [2](daily/en/2026-11-02.md) · [1](daily/en/2026-11-01.md)

**Oct**：[31](daily/en/2026-10-31.md) · [30](daily/en/2026-10-30.md) · [29](daily/en/2026-10-29.md) · [28](daily/en/2026-10-28.md) · [27](daily/en/2026-10-27.md) · [26](daily/en/2026-10-26.md) · [25](daily/en/2026-10-25.md) · [24](daily/en/2026-10-24.md) · [23](daily/en/2026-10-23.md) · [22](daily/en/2026-10-22.md) · [21](daily/en/2026-10-21.md) · [20](daily/en/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · Updated daily by GitHub Actions · <a href="DEVELOPMENT.md">Development</a></sub>
</div>
