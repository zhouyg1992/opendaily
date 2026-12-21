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
## [Dec 21, 2026 · Mon](daily/en/2026-12-21.md)

> A clear signal runs through today's batch: AI capability is moving down the stack, from hosted APIs into local runtimes and vertical workflows. Whether it is pooling free model endpoints, running MoE models on consumer GPUs, or letting agents operate directly on codebases and browsers,

### AI Infrastructure / Models

* **[tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)** — Aggregates free tiers from 87 LLM providers behind one OpenAI-compatible endpoint, with smart routing, automatic failover, and encrypted key storage.

  > Angle: Borrow the quota-aware routing idea to build a managed model gateway for small teams that automatically switches to the cheapest available endpoint and handles…

* **[google/GNM](https://github.com/google/GNM)** — Google's open ecosystem of parametric human models, starting with GNM Head, offering high-fidelity 3D human geometry and a perception stack for computer vision, graphics,

  > Angle: This is an infrastructure signal: parametric human models have long been locked behind commercial vendors.

* **[NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)** — NVIDIA's open PyTorch framework for physics machine learning, offering reusable components and end-to-end training recipes for CFD, PDEs, and engineering simulation.

  > Angle: Treat it as the base layer for vertical simulation SaaS: wrap pretrained models and templates for one industry such as thermal or fluid design,

* **[NandhaKishorM/laya](https://github.com/NandhaKishorM/laya)** — A non-autoregressive System 1 decision engine that makes typed classification, scoring, and yes/no decisions over any text in one forward pass, across 100+ languages,

  > Angle: Use it as a cheap judgment layer inside agent workflows: local routing, filtering, and confidence gating so expensive LLM calls are reserved for steps that…

* **[V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp)** — CUDA extensions for llama.cpp that cache MoE experts in VRAM and overlap PCIe transfers with inference, letting a 24GB consumer GPU run 95B-class sparse models.

  > Angle: A trend signal: MoE sparsity is pulling large models onto consumer hardware. Build one-click local deployment and tuning around it,

### Developer Tools / CLI

* **[1jehuang/jcode](https://github.com/1jehuang/jcode)** — A high-performance coding agent harness written in Rust that runs multiple agents in parallel over one shared background process, built for heavy multi-agent development workflows.

  > Angle: Borrow the shared background process model to build a team-facing agent task dashboard that centralizes parallel coding jobs, logs, and artifacts,

### Frontend / Design

* **[azakhary/humanoit](https://github.com/azakhary/humanoit)** — An open-source 3D character editor in the browser covering body and face sculpting, strand-based hair grooming, garment design, and animation,

  > Angle: Borrow its browser workflow to build a lightweight character asset marketplace for indie game and short-video creators, linking editing, export,

### Data / Infrastructure

* **[dagucloud/dagu](https://github.com/dagucloud/dagu)** — A self-hostable workflow orchestrator that turns scripts, SSH commands, and containers into DAGs via declarative YAML.

  > Angle: Target internal automation for small teams: wrap its YAML workflows and web UI as a managed service for ops and business users,

### Security / Privacy

* **[openhackai/OpenHack](https://github.com/openhackai/OpenHack)** — A local AI security scanner that reviews source code, assigns focused reviews, challenges candidate findings, and pentests authorized web apps in a Docker sandbox with…

  > Angle: Target the pre-launch security checkup: wrap its source scan and sandbox pentest as a CI step that blocks on findings with PoCs,

### Vertical Tools / Skills

* **[tt-a1i/archify](https://github.com/tt-a1i/archify)** — An agent skill that turns ideas, docs, or codebases into standalone interactive HTML diagrams, with ten diagram types, architecture diagnosis,

  > Angle: Package it as a deliverable generator for code review and architecture docs: auto-produce shareable interactive diagrams inside PR flows instead of hand-drawn…

[This issue (Markdown)](daily/en/2026-12-21.md)

### Archive

#### 2026

**Dec**：[21](daily/en/2026-12-21.md) · [20](daily/en/2026-12-20.md) · [19](daily/en/2026-12-19.md) · [18](daily/en/2026-12-18.md) · [17](daily/en/2026-12-17.md) · [16](daily/en/2026-12-16.md) · [14](daily/en/2026-12-14.md) · [13](daily/en/2026-12-13.md) · [12](daily/en/2026-12-12.md) · [11](daily/en/2026-12-11.md) · [10](daily/en/2026-12-10.md) · [9](daily/en/2026-12-09.md) · [8](daily/en/2026-12-08.md) · [7](daily/en/2026-12-07.md) · [6](daily/en/2026-12-06.md) · [5](daily/en/2026-12-05.md) · [4](daily/en/2026-12-04.md) · [3](daily/en/2026-12-03.md) · [1](daily/en/2026-12-01.md)

**Nov**：[30](daily/en/2026-11-30.md) · [29](daily/en/2026-11-29.md) · [28](daily/en/2026-11-28.md) · [27](daily/en/2026-11-27.md) · [26](daily/en/2026-11-26.md) · [25](daily/en/2026-11-25.md) · [24](daily/en/2026-11-24.md) · [23](daily/en/2026-11-23.md) · [22](daily/en/2026-11-22.md) · [21](daily/en/2026-11-21.md) · [20](daily/en/2026-11-20.md) · [19](daily/en/2026-11-19.md) · [12](daily/en/2026-11-12.md) · [11](daily/en/2026-11-11.md) · [10](daily/en/2026-11-10.md) · [9](daily/en/2026-11-09.md) · [8](daily/en/2026-11-08.md) · [7](daily/en/2026-11-07.md) · [6](daily/en/2026-11-06.md) · [5](daily/en/2026-11-05.md) · [4](daily/en/2026-11-04.md) · [3](daily/en/2026-11-03.md) · [2](daily/en/2026-11-02.md) · [1](daily/en/2026-11-01.md)

**Oct**：[31](daily/en/2026-10-31.md) · [30](daily/en/2026-10-30.md) · [29](daily/en/2026-10-29.md) · [28](daily/en/2026-10-28.md) · [27](daily/en/2026-10-27.md) · [26](daily/en/2026-10-26.md) · [25](daily/en/2026-10-25.md) · [24](daily/en/2026-10-24.md) · [23](daily/en/2026-10-23.md) · [22](daily/en/2026-10-22.md) · [21](daily/en/2026-10-21.md) · [20](daily/en/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · Updated daily by GitHub Actions · <a href="DEVELOPMENT.md">Development</a></sub>
</div>
