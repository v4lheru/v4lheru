<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:6d28d9,100:d97757&height=200&section=header&text=Uros%20Pesic&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=Applied%20AI%20Engineer&descSize=20&descAlignY=58&animation=fadeIn" width="100%" alt="Uros Pesic, Applied AI Engineer" />

<a href="https://github.com/v4lheru"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3000&pause=900&color=A78BFA&center=true&vCenter=true&width=620&lines=Building+Syntunia%3A+fine-tuning+made+simple;Multi-agent+orchestration;Retrieval-augmented+generation+(RAG);LLM+evaluation+and+backtesting;MCP+servers+and+tool+use;Production+AI%2C+measured+end+to+end" alt="Multi-agent orchestration, RAG, LLM evaluation, MCP servers, production AI" /></a>

<p>
  <a href="https://doyoueven.ai"><img src="https://img.shields.io/badge/doyoueven.ai-0f172a?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://www.linkedin.com/in/pesicuros"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:pesic.uros@yahoo.com"><img src="https://img.shields.io/badge/Email-6d28d9?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=v4lheru&style=for-the-badge&color=d97757&label=PROFILE+VIEWS" alt="Profile views" />
</p>

</div>

## About

I design, ship and own production AI systems end to end: multi-agent orchestration, retrieval-augmented generation, MCP servers and event-driven workflow engines. Today I lead AI workflow engineering in-house, building LLM and agentic systems used across marketing, sales, customer success, finance and IT.

I measure before I trust. Every system I ship comes with its own evals, backtests or ground-truth scoring, and I test whether AI is the right tool before building with it.

> [!TIP]
> On one matching problem, a plain rule found the right record **71%** of the time at zero cost. An LLM found it **47%** of the time. So the rule does the work, and the model only settles the close calls.

## 🚀 Currently building: Syntunia

<table>
<tr>
<td>

**[Syntunia](https://syntunia.com)** is a platform for building your own fine-tuned models: synthetic data generation, fine-tuning, evaluation and inference in one place, built on the open-source [Synaptic Tuner](https://github.com/ProfSynapse/Synaptic-Tuner) engine. Run it in the cloud on GPU credits, or fully local and free as a desktop app.

- One React + TypeScript interface shipped to both web and a **Tauri** desktop app
- Node/TypeScript control plane with a **custom agent runtime** that drives the engine
- Serverless GPU training and inference, with a managed fallback provider
- Supabase Postgres with every read and write going through the API, and an append-only credit ledger

<img src="https://img.shields.io/badge/status-pre--launch-6d28d9?style=flat-square" alt="Status: pre-launch" />
<img src="https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white" alt="Tauri" />
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
<img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" />

</td>
</tr>
</table>

## How I build AI systems

```mermaid
flowchart LR
    A([Problem]) --> B[Deterministic baseline]
    B --> C{Does an LLM<br/>beat it?}
    C -- no --> B
    C -- yes --> D[LLM where it wins]
    D --> E[Eval and backtest harness]
    E --> F[Guardrails and human override]
    F --> G[Deploy and monitor]
    G -. new data .-> E
```

## What I build

<table>
<tr>
<td width="50%" valign="top">

**🧠 Agent orchestration**<br/>
Teams of specialist agents with a lead that sizes work, isolates each task in its own git worktree and accepts nothing without a recorded test run.

</td>
<td width="50%" valign="top">

**🔎 Retrieval (RAG)**<br/>
Cited answers over document collections: boundary-aware chunking, row-aware chunking for spreadsheets, OCR for scans, vector search and incremental, atomic re-indexing.

</td>
</tr>
<tr>
<td valign="top">

**⚖️ LLM decision systems**<br/>
Risk and classification models where an LLM makes the call and a human can always overrule it, validated on backtest harnesses across prompt versions before going live.

</td>
<td valign="top">

**🧾 Reconciliation pipelines**<br/>
LLM adjudication over large tabular data, scored per segment against ground truth, with byte-identical reruns and offline test suites.

</td>
</tr>
<tr>
<td valign="top">

**⚙️ Workflow automation**<br/>
Large n8n flows (90+ steps), Slack bots that track thread state, intake and routing pipelines into ticketing and ERP systems.

</td>
<td valign="top">

**🔌 MCP servers and integrations**<br/>
Connectors that give AI assistants structured, validated access to the tools teams already use.

</td>
</tr>
</table>

## Featured open source

<p align="center">
  <a href="https://github.com/v4lheru/repacted-plugin"><img src="https://github-readme-stats.vercel.app/api/pin/?username=v4lheru&repo=repacted-plugin&theme=tokyonight&hide_border=true" alt="rePACTed" /></a>
  <a href="https://github.com/Synaptic-Labs-AI/PACT-Plugin"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Synaptic-Labs-AI&repo=PACT-Plugin&theme=tokyonight&hide_border=true" alt="PACT" /></a>
  <a href="https://github.com/v4lheru/obsidian-kb-pipeline"><img src="https://github-readme-stats.vercel.app/api/pin/?username=v4lheru&repo=obsidian-kb-pipeline&theme=tokyonight&hide_border=true" alt="obsidian-kb-pipeline" /></a>
  <a href="https://github.com/v4lheru/trello-mcp-server"><img src="https://github-readme-stats.vercel.app/api/pin/?username=v4lheru&repo=trello-mcp-server&theme=tokyonight&hide_border=true" alt="trello-mcp-server" /></a>
</p>

| Project | What it is |
|---|---|
| [**rePACTed**](https://github.com/v4lheru/repacted-plugin) | Claude Code plugin that turns one session into a small engineering team: a lead, specialists in isolated worktrees, evidence checks before acceptance, secret and git-safety guards, an in-repo task log and a knowledge base. Fork of PACT. |
| [**PACT**](https://github.com/Synaptic-Labs-AI/PACT-Plugin) | Agent orchestration framework for Claude Code (Prepare, Architect, Code, Test). Contributor with 13 merged PRs; author of the Telegram bridge that lets a running agent pause and ask a human before it continues. |
| [**obsidian-kb-pipeline**](https://github.com/v4lheru/obsidian-kb-pipeline) | Distills durable knowledge from every Claude Code session into an Obsidian wiki and feeds it back into agent memory, so each session starts smarter. |
| [**trello-mcp-server**](https://github.com/v4lheru/trello-mcp-server) | MCP server giving AI assistants structured read and write access to Trello. 14 forks, outside contributors. |

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it is |
|---|---|
| [**generic-mcp-template**](https://github.com/v4lheru/generic-mcp-template) | TypeScript starter for MCP servers with Zod validation and a modular tool layout. |
| [**hubspot-mcp**](https://github.com/v4lheru/hubspot-mcp) | MCP server for HubSpot CRM: contacts, companies, deals and engagements. |
| [**LLM-Scraping**](https://github.com/v4lheru/LLM-Scraping) | Tracks when OpenAI, Google, Anthropic and Perplexity crawlers hit a site, with a live dashboard. |
| [**universal-web-crawler**](https://github.com/v4lheru/universal-web-crawler) | Crawler with four fallback strategies: HTTP, proxy, Wayback Machine and Puppeteer. |
| [**Synaptic-Slack-Bot-v2**](https://github.com/v4lheru/Synaptic-Slack-Bot-v2) | Multi-model Slack bot via OpenRouter with per-channel model selection and threaded conversations. |
| [**linkedin-comments-telegram**](https://github.com/v4lheru/linkedin-comments-telegram) | Watches LinkedIn post engagement and forwards it to Telegram in real time. |
| [**n8n-obsidian**](https://github.com/v4lheru/n8n-obsidian) | n8n to Obsidian bridge for automated knowledge management. |
| [**reddit-post-fetcher**](https://github.com/v4lheru/reddit-post-fetcher) | Reddit API client with OAuth and rate-limit handling. |

</details>

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,react,nextjs,fastapi,nodejs,tailwind&theme=dark" alt="Languages and frameworks" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,supabase,redis,docker,kubernetes,terraform,gcp,githubactions,gitlab,obsidian&theme=dark" alt="Data and infrastructure" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white" alt="BigQuery" />
  <img src="https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgvector" />
  <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm" />
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white" alt="Railway" />
</p>

<details>
<summary><b>Full skills list</b></summary>
<br/>

| Area | Tools |
|---|---|
| Agents and orchestration | Claude Code, multi-agent orchestration, tool use, MCP servers, n8n (self-hosted, queue mode), structured outputs |
| Models and retrieval | Claude, OpenAI, Gemini and Vertex AI, embeddings, BigQuery vector search, pgvector |
| Evaluation | eval and backtest harnesses over versioned prompts, ground-truth scoring, guardrail tests, pytest, Vitest |
| Languages and frameworks | Python, TypeScript, SQL, FastAPI, Next.js, React |
| Data and infrastructure | PostgreSQL, BigQuery, Supabase, Docker, Kubernetes and Helm, Terraform, GitLab CI, GitHub Actions, Railway |
| Integrations | Slack, Jira, CRMs, ERPs, Google Workspace, Monday.com, Apify |

</details>

## GitHub activity

<p align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=v4lheru&theme=tokyonight" alt="Contribution graph" />
</p>

<p align="center">
  <img height="170" src="https://streak-stats.demolab.com?user=v4lheru&theme=tokyonight&hide_border=true" alt="Contribution streak" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=v4lheru&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

## Speaking and teaching

| | |
|---|---|
| 🎤 **DSC Europe 26** | *Switching Into AI and Automation: A Beginner's Roadmap* |
| 🎤 **Spotlight 2026** | *Build the Marketing Tool You Wish Existed* |
| 🎤 **Winter Analytics Summit 2026** | *AI for Data Analysts* |
| 🎤 **DSC Europe 25** | *The Reality of AI in Marketing* |
| 🎓 **[Uprighted](https://www.uprighted.com/)** | Teaching Assistant, AI Prompt Engineering and Agentic Workflows (2025 to present) |
| 🎓 **Uplimit** | Teaching Assistant, AI and Machine Learning |
| 🎓 **Mindstudio Academy** | Head of Assessment |

**Certifications:** USAII Certified Artificial Intelligence Scientist · GitHub Foundations and GitHub Actions · PCEP Python · Strategic Integration of AI in Business (Yeshiva University)

<div align="center">

<sub>Open to interesting AI engineering problems. Reach me on <a href="https://www.linkedin.com/in/pesicuros">LinkedIn</a> or at <a href="https://doyoueven.ai">doyoueven.ai</a>.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:d97757,50:6d28d9,100:0f172a&height=110&section=footer" width="100%" alt="" />

</div>
