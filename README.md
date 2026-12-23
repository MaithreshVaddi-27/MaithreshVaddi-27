<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/01-hero-monograph-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="./assets/01-hero-monograph-light.svg"/>
    <img src="./assets/01-hero-monograph-dark.svg" alt="Maithresh Vaddi: Verifiable AI systems, built from first principles" width="100%"/>
  </picture>
</p>

<p align="center">
  <a href="https://maithresh.pages.dev/"><strong>maithresh.pages.dev</strong></a> ·
  <a href="https://www.linkedin.com/in/maithreshvaddi/">LinkedIn</a> ·
  <a href="mailto:maithreshvaddi16@gmail.com">maithreshvaddi16@gmail.com</a> ·
  <a href="https://leetcode.com/u/MaithreshV/">LeetCode</a>
</p>

# Maithresh Vaddi — AI/ML & Backend Engineering

Final-year B.Tech CSE student (KMIT, Hyderabad) · Open to AI, Generative AI, Agentic AI and Backend internships — Hyderabad first, then Visakhapatnam, Vijayawada, Bengaluru and the rest of South India, on-site, hybrid, or remote.

I build local-first AI tools in Python and TypeScript. Code handles the deterministic parts: routing, filtering, hashing, state. The model only does fuzzy reasoning, and I check its output before it counts as an answer.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/02-system-topology-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="./assets/02-system-topology-light.svg"/>
    <img src="./assets/02-system-topology-dark.svg" alt="System architecture linking local inference runtimes, verification kernel, and downstream applications and automations" width="100%"/>
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/03-proof-strip-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="./assets/03-proof-strip-light.svg"/>
    <img src="./assets/03-proof-strip-dark.svg" alt="Proof strip: 5 featured projects, about 1,300 tests, 52 agent skills, 13 automations" width="100%"/>
  </picture>
</p>

---

## Selected work

Demos and architecture notes: [maithresh.pages.dev/#workbench](https://maithresh.pages.dev/#workbench).

- **[Citelatch](https://github.com/MaithreshVaddi-27/Citelatch/tree/feature/citelatch-rebrand)**

  I built Citelatch because a fluent answer with a fake citation is worse than no answer at all. Every claim is checked against retrieved evidence first: supported, contradicted, or withheld (`ABSTAIN`). On the frozen 27-query baseline (2026-12-23), Ollama `granite4.2:3b` matched 22/27 answer-or-abstain outcomes (0.8148, +18.5pp over MLX Llama 3.2 3B) with citation correctness 0.7632 and Recall@8 0.9583, and the offline RAGTruth bootstrap reproduced bit-for-bit (AUROC 0.293603). 1,176 backend and 134 frontend tests pass.

- **[Agentic DocuChat](https://github.com/MaithreshVaddi-27/MCP_Agentic_DocuChat)**

  I wanted PDF answers I could verify, so DocuChat pins every reply to its exact source pages and runs fully offline. It rejects stale indexes instead of quietly answering from them. 102 tests.

- **[Resume Crew](https://github.com/MaithreshVaddi-27/Resume_Crew)**

  Most resume tools will happily invent experience for you. Resume Crew refuses to. It only rewrites what is actually evidenced in your resume and the job description, then exports nine artifacts you can inspect. Telemetry off by default.

- **[CareerOS-Pro](https://github.com/MaithreshVaddi-27/CareerOS-Pro)**

  Hunting across six job boards got messy, so I built one local tracker that normalizes every listing the same way. Missing fields stay honestly `unknown`, duplicates die by hash, and a human approves before anything is applied.

- **[MCP Agents Suite](https://github.com/MaithreshVaddi-27/MCP_SkillMap_Agent)**

  Four small CLI agents: [SkillMap](https://github.com/MaithreshVaddi-27/MCP_SkillMap_Agent), [SalaryInsights](https://github.com/MaithreshVaddi-27/MCP_SalaryInsights_Agent), [CourseFinder](https://github.com/MaithreshVaddi-27/MCP_CourseFinder_Agent), and [Inbox Summarizer](https://github.com/MaithreshVaddi-27/MCP_Email_Inbox_Summarizer). Each talks to live services, remembers the conversation, and retries instead of dying on the first API hiccup. The inbox one only ever drafts, never sends.

- **[open-skillbook](https://github.com/MaithreshVaddi-27/open-skillbook)**

  I kept catching coding agents guessing instead of checking, so I wrote 52 skill playbooks where every rule comes with a small Python auditor that verifies it: contrast ratios, migration locks, auth boundaries. Zero dependencies.

---

## Voice & automation

- **[Home Credit LAP Voice Agent](https://github.com/MaithreshVaddi-27/home-credit-lap-voice-agent)** pre-screens Loan Against Property calls (Hindi and English, up to ₹75 lakh) on Retell AI. It follows a 7-rule checklist with hard stops for things like agricultural land or cash income, and hands off to a specialist when it should. Seven test call transcripts are in the repo, caveats included.

- **[AI Workflow Automations](https://github.com/MaithreshVaddi-27/Ai-Workflow-Automations)** is 13 flows I actually wired up: 10 in n8n (including a Telegram shopping assistant that takes voice notes and a [live podcast webhook](https://podease-pro.lovable.app/)), 2 in Make, and 1 RPA flow for Excel email.

- **[AI Game Dev Crew](https://github.com/MaithreshVaddi-27/AI-Game-Dev-Crew)** and **[AI Blog Writer Crew](https://github.com/MaithreshVaddi-27/Ai-Blog-Writer-Crew)** are 3-agent CrewAI pipelines. One turns a one-line game idea into a playable browser game, the other turns a topic into a Markdown draft.

<details>
<summary>Portfolio, college projects & audio</summary>
<br>

- **[maithresh.sh](https://github.com/MaithreshVaddi-27/maithresh.sh)**: the portfolio site behind [maithresh.pages.dev](https://maithresh.pages.dev/), built with React, Vite, and the Astryx Design System.
- **[CrimeSleuth](https://github.com/MaithreshVaddi-27/CrimeSleuth)** and **[SignatureSense](https://github.com/MaithreshVaddi-27/SignatureSense)**: college team projects from KMIT. A forensic case tool that summarizes evidence with Gemini, and a signature classifier built on TensorFlow/Keras.
- **[F5-tts-podcast-generator](https://github.com/MaithreshVaddi-27/F5-tts-podcast-generator)**: voice cloning and podcast generation in a Kaggle notebook, with a small Gradio UI.

</details>

---

## Toolchain

The short version, by job:

| Area | Tools |
|---|---|
| AI, retrieval & agents | LangGraph, LangChain, CrewAI, MCP, Qdrant, ChromaDB, ONNX Runtime, Ollama, llama.cpp, MLX, Gemini, Retell AI |
| Backend & data | Python, TypeScript, FastAPI, Flask, Node.js, SQLAlchemy, MySQL, MongoDB, Redis, SQLite |
| Frontend | React, Vite, Astryx |
| Automation & testing | n8n, Make, Docker, pytest, Vitest, Playwright, k6, Ruff, GitHub Actions |

---

## Background

B.Tech CSE at Keshav Memorial Institute of Technology, Hyderabad (2023–2027). CGPA 8.0/10.

My GitHub activity, drawn as a contribution graph (Pac-Man is chasing every square that has a commit behind it).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MaithreshVaddi-27/MaithreshVaddi-27/output/pacman-contribution-graph-dark.svg?palette=cobalt"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/MaithreshVaddi-27/MaithreshVaddi-27/output/pacman-contribution-graph.svg?palette=cobalt"/>
    <img src="https://raw.githubusercontent.com/MaithreshVaddi-27/MaithreshVaddi-27/output/pacman-contribution-graph.svg?palette=cobalt" alt="GitHub contribution activity graph" width="100%"/>
  </picture>
</p>
