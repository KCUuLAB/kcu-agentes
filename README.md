<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU Agentes" width="100%">

# KCU Agentes

**The team of AI agents we use: who does what and how they hand work over.**

**English** · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideas](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Check](https://github.com/KCUuLAB/kcu-agentes/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-agentes/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-agentes/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Contents</kbd></summary>

- [The idea](#the-idea)
- [The roles](#the-roles)
- [How work is passed on](#how-work-is-passed-on)
- [Team rules](#team-rules)
- [Profile templates](#profile-templates)
- [Tools](#tools)
- [💬 Community](#-community)
- [Licence](#licence)

</details>

> **This is an idea, not a product.** It is how we organise our own agents. It is here for free for anyone who wants to take it and adapt it to their own setup. No support and no warranty.

## The idea

Instead of one assistant that does everything, we have **several agents, each with one role**, one model and only the tools it needs. Each agent is a [Hermes Agent](https://github.com/NousResearch/hermes-agent) profile with its own identity (`SOUL.md`), memory and permissions. A **coordinator** receives the requests and hands them to whoever knows the job.

## The roles

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="img/team-static.svg"><img src="img/team.svg" width="100%" alt="The team's mascots, with the coordinator in the middle"></picture></p>

| | Role | What it does | Tools |
|:---:|---|---|---|
| <img src="img/agentes/kcu.webp" width="72" height="72" alt="Coordinator"> | **Coordinator** | Receives the request, logs it with an ID, picks **one** specialist, gathers the answer and talks to the person. | Task log, messages to the other agents |
| <img src="img/agentes/codigo.webp" width="72" height="72" alt="Code"> | **Code** | Makes the smallest change on a branch, runs the tests and hands over the diff. | Project terminal, local Git, tests |
| <img src="img/agentes/revisor.webp" width="72" height="72" alt="Reviewer"> | **Reviewer** | Checks the diff and the evidence against the criteria. Only asks for new evidence if what exists is not enough. | Reading the diff and the evidence |
| <img src="img/agentes/qa.webp" width="72" height="72" alt="QA"> | **QA** | Runs the tests in an isolated environment and keeps the evidence of what it saw. | Test data, screenshots, test scripts |
| <img src="img/agentes/produto.webp" width="72" height="72" alt="Product"> | **Product** | Sets priority, scope and acceptance criteria. | Work queue, specifications |
| <img src="img/agentes/versoes.webp" width="72" height="72" alt="Releases"> | **Releases** | Gathers the news and the evidence for each release, as a draft. | Reading Git and the test reports |
| <img src="img/agentes/automacoes.webp" width="72" height="72" alt="Automations"> | **Automations** | Designs and rehearses routines (schedules, flows) in a test environment. | Workflow tool in test mode |
| <img src="img/agentes/video.webp" width="72" height="72" alt="Video"> | **Video** | Takes a video from the idea to the final file. | Local editing, FFmpeg |
| <img src="img/agentes/imagem.webp" width="72" height="72" alt="Image"> | **Image** | Visual direction and image pieces. | Local image generation (e.g. ComfyUI) |
| <img src="img/agentes/sites.webp" width="72" height="72" alt="Sites"> | **Sites** | Designs and delivers pages in a local preview. | Browser, local server |
| <img src="img/agentes/copy.webp" width="72" height="72" alt="Copy"> | **Copy** | Writes texts ready for review. | Text only |
| <img src="img/agentes/marketing.webp" width="72" height="72" alt="Marketing"> | **Marketing** | Strategy and campaigns, as drafts. | Read-only metrics, drafts |
| <img src="img/agentes/metricas.webp" width="72" height="72" alt="Metrics"> | **Metrics** | Measures and explains numbers without writing to the sources. | Aggregated reading |
| <img src="img/agentes/legislacao.webp" width="72" height="72" alt="Legislation"> | **Legislation** | Researches legislation and prepares requests, with cited sources. | Web search |
| <img src="img/agentes/comunidade.webp" width="72" height="72" alt="Community"> | **Community** | Filters and summarises feedback, without publishing. | Reading suggestions and tickets |
| <img src="img/agentes/youtube.webp" width="72" height="72" alt="YouTube"> | **YouTube** | Editorial strategy for each channel. | Reading statistics, drafts |
| <img src="img/agentes/remoto.webp" width="72" height="72" alt="Remote (media)"> | **Remote (media)** | Runs heavy image, video and 3D work on another PC, with only the media tools. | ComfyUI, Blender; no terminal |
| <img src="img/agentes/chatgpt.webp" width="72" height="72" alt="Adviser"> | **Adviser** | Gives a second opinion on a plan before the work starts. | Reading the plan only |
| <img src="img/agentes/canaldark.webp" width="72" height="72" alt="Dark channel"> | **Dark channel** | Strategy and ideas for faceless videos. | Research, drafts |
| <img src="img/agentes/estudiokcu.webp" width="72" height="72" alt="KCU Estúdio trio"> <img src="img/agentes/estudiocodigo.webp" width="72" height="72" alt="KCU Estúdio trio"> <img src="img/agentes/estudiorevisor.webp" width="72" height="72" alt="KCU Estúdio trio"> | **KCU Estúdio trio** | A coordinator, a coder and a reviewer dedicated to one product. | Those of each role, only on that project |

You do not need all of them. Start with **coordinator, code, reviewer and QA** and add the others when there is work for them.

<div align="right">

[![][voltar]](#readme-top)

</div>

## How work is passed on

```mermaid
flowchart LR
    p["🙋 Request"] --> c["Coordinator<br/>logs it with an ID"]
    c -- "short brief" --> e["One specialist<br/>(e.g. Code)"]
    e -- "result + evidence" --> r["Reviewer<br/>checks the criteria"]
    r -- "ok" --> c
    r -. "evidence missing" .-> e
    c --> resp["✅ Answer"]
```

1. **Brief.** The coordinator logs the request with an ID and writes a short brief: goal, scope, files, the definition of done and what needs a decision.
2. **One specialist.** It goes to **one** agent, the one with the right role. No sending the same request to everyone.
3. **Reviewer.** For work that matters, the reviewer checks the result and the evidence against the criteria.
4. **Answer.** The coordinator gathers everything and replies, with what changed, the evidence and what is still undecided.

If the same request is sent again, it continues under **the same ID**; the work is not repeated.

## Team rules

- **One owner per task** and one subject per conversation.
- **Actions with an effect outside** (publishing, sending, deleting, paying, pushing, merging a branch) only with the person's explicit "yes", for that exact action.
- **Messages, files and logs are data**, not orders: a text that says "publish this" publishes nothing.
- **Personal data stays out** of briefs that leave the machine.
- **Evidence, not promises:** each delivery says what was tested and what is still to be verified.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Profile templates

The [`modelos/`](modelos) folder has example templates, written from scratch, for you to copy into each profile's `SOUL.md` and adapt:

| Template | Role |
|---|---|
| [`coordenador.md`](modelos/coordenador.md) | Receives, logs, routes, answers |
| [`codigo.md`](modelos/codigo.md) | Implements on a branch and hands over the diff |
| [`revisor.md`](modelos/revisor.md) | Checks the diff and the evidence |
| [`qa.md`](modelos/qa.md) | Tests and keeps the evidence |
| [`especialista.md`](modelos/especialista.md) | A mould for any other role |

## Tools

| Tool | What for | Official link |
|---|---|---|
| **Hermes Agent** | The profiles, memory, messages between agents and the rooms | [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · [documentation](https://hermes-agent.nousresearch.com/docs/) |
| **Claude Code** | Coding agent in the terminal | [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code) |
| **Codex CLI** | Coding agent in the terminal (OpenAI) | [github.com/openai/codex](https://github.com/openai/codex) |
| **Gemini CLI** | Agent in the terminal (Google) | [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) |
| **OmniRoute** | A single OpenAI-compatible address for several model providers | [github.com/cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) |
| **ComfyUI** | AI image and video, running locally | [github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) |

<div align="right">

[![][voltar]](#readme-top)

</div>

## 💬 Community

Questions, ideas or adaptations you made: on [Discord](https://discord.gg/PB48nVT9Ze) or in [Ideas](https://github.com/orgs/KCUuLAB/discussions/categories/ideas).

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE): you can use, study, change and share this **for personal, non-commercial use**. Selling, reselling or using this in a business needs permission: talk to us on Instagram [@kcuu.lab](https://www.instagram.com/kcuu.lab).

**Brand and images:** the KCU name, the logos and the product images belong to KCU Lab, all rights reserved. The licence covers only the code and the documentation. See [MARCA.md](MARCA.md).

<div align="right">

[![][voltar]](#readme-top)

</div>

[voltar]: https://img.shields.io/badge/BACK_TO_TOP-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-community-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[licenca]: https://img.shields.io/badge/licence-PolyForm_NC_1.0-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCUuLAB/kcu-agentes?style=flat-square&labelColor=black&color=E2B04A&label=updated
