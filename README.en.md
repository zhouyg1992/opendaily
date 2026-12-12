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
## [Dec 12, 2026 · Sat](daily/en/2026-12-12.md)

> Today's batch points to a clear shift: AI tooling is moving from 'it works' to 'it works for me, on my terms.' Local models, model routers, self-hosted gateways, and engineering plugins for coding agents all suggest developers want control over cost, privacy, and workflow, not just API access.

### AI / Agents

* **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** — An open-source plugin from Google that uses an 'elephant' to hold project context and draft specs, then 'goldfish' reviewers to examine the draft without prior conversation,

  > Angle: For engineering teams doing spec review with Claude Code or Codex. The insight is context isolation as a workflow: a fresh reviewer catches what the author's…

* **[Prism-Shadow/penguin-harness](https://github.com/Prism-Shadow/penguin-harness)** — A self-described 'self-evolving Harness OS' where multiple agent apps share model tokens and agent memory, improving at the harness layer while the model stays fixed.

  > Angle: For developers running several agent apps at once. The angle is shared token budgets and memory as infrastructure.

### AI Infrastructure / Models

* **[51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai)** — One command checks your hardware, picks the best uncensored local model from hundreds, then installs and tunes it in Ollama. Works on desktop and phone, fully offline.

  > Angle: For privacy-conscious users tired of cloud refusals. The wedge is model selection: most people can't match GGUF quants to VRAM.

* **[router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)** — Wraps CLI tools like Antigravity, Codex, and Claude Code into OpenAI-, Gemini-, and Claude-compatible API services,

  > Angle: Useful for teams juggling multiple CLI accounts and providers. The play is the compatibility layer and local proxy, not another chat UI.

* **[weave-os/router](https://github.com/weave-os/router)** — A model router for agentic systems that uses an HMM classifier to pick a model per request in under 50ms, compatible with Anthropic, OpenAI, and Gemini APIs,

  > Angle: For teams already spending across multiple models. The wedge is automatic downgrade by task difficulty: savings without touching client code.

### Developer Tools / CLI

* **[Ray-lea/Argus](https://github.com/Ray-lea/Argus)** — A Rust and GPUI rewrite of the Windows task manager that calls native APIs directly, launching and sorting an order of magnitude faster than the built-in tool,

  > Angle: Targets Windows developers and IT admins frustrated by the stock task manager. Own the 'machine is slow, find the culprit fast' moment,

### Data / Infrastructure

* **[garethgeorge/backrest](https://github.com/garethgeorge/backrest)** — A web UI and orchestrator on top of restic that wraps the CLI for creating repos, browsing snapshots, and restoring files.

  > Angle: For self-hosters who want restic's reliability without memorizing commands. The gap is restore UX: making recovery clickable is the product,

### Security / Privacy

* **[pocket-id/pocket-id](https://github.com/pocket-id/pocket-id)** — An OpenID Connect certified OAuth 2.0 provider that only supports passkey login, no passwords. Aims to be a much lighter self-hosted identity option than Keycloak or ORY Hydra for…

  > Angle: For teams self-hosting internal tools and bouncing off Keycloak's config. The differentiator is passwordless by default. Start with small-team SSO, then expand.

### Vertical Tools / Skills

* **[abhinavxd/libredesk](https://github.com/abhinavxd/libredesk)** — A single-binary, self-hosted support desk that unifies email, live chat, and WhatsApp in one shared inbox, with a help center and AI features.

  > Angle: For small teams that want self-hosted support without Chatwoot's complexity. Lead with single-binary deployment and sell to budget- or compliance-constrained…

* **[spin311/epic-free-games-claim](https://github.com/spin311/epic-free-games-claim)** — A browser extension that checks Epic, Steam, GOG, IndieGala, and Prime Gaming on a schedule and auto-claims free games. Chrome and Firefox, open source and free.

  > Angle: For heavy gamers who don't want to manually chase giveaways. Own the narrow auto-claim job, and build stickiness through multi-store coverage and scheduling,

[This issue (Markdown)](daily/en/2026-12-12.md)

### Archive

#### 2026

**Dec**：[12](daily/en/2026-12-12.md) · [11](daily/en/2026-12-11.md) · [10](daily/en/2026-12-10.md) · [9](daily/en/2026-12-09.md) · [8](daily/en/2026-12-08.md) · [7](daily/en/2026-12-07.md) · [6](daily/en/2026-12-06.md) · [5](daily/en/2026-12-05.md) · [4](daily/en/2026-12-04.md) · [3](daily/en/2026-12-03.md) · [1](daily/en/2026-12-01.md)

**Nov**：[30](daily/en/2026-11-30.md) · [29](daily/en/2026-11-29.md) · [28](daily/en/2026-11-28.md) · [27](daily/en/2026-11-27.md) · [26](daily/en/2026-11-26.md) · [25](daily/en/2026-11-25.md) · [24](daily/en/2026-11-24.md) · [23](daily/en/2026-11-23.md) · [22](daily/en/2026-11-22.md) · [21](daily/en/2026-11-21.md) · [20](daily/en/2026-11-20.md) · [19](daily/en/2026-11-19.md) · [12](daily/en/2026-11-12.md) · [11](daily/en/2026-11-11.md) · [10](daily/en/2026-11-10.md) · [9](daily/en/2026-11-09.md) · [8](daily/en/2026-11-08.md) · [7](daily/en/2026-11-07.md) · [6](daily/en/2026-11-06.md) · [5](daily/en/2026-11-05.md) · [4](daily/en/2026-11-04.md) · [3](daily/en/2026-11-03.md) · [2](daily/en/2026-11-02.md) · [1](daily/en/2026-11-01.md)

**Oct**：[31](daily/en/2026-10-31.md) · [30](daily/en/2026-10-30.md) · [29](daily/en/2026-10-29.md) · [28](daily/en/2026-10-28.md) · [27](daily/en/2026-10-27.md) · [26](daily/en/2026-10-26.md) · [25](daily/en/2026-10-25.md) · [24](daily/en/2026-10-24.md) · [23](daily/en/2026-10-23.md) · [22](daily/en/2026-10-22.md) · [21](daily/en/2026-10-21.md) · [20](daily/en/2026-10-20.md)

<!-- DIGEST:END -->

---

<div align="center">
  <sub>MIT License · Updated daily by GitHub Actions · <a href="DEVELOPMENT.md">Development</a></sub>
</div>
