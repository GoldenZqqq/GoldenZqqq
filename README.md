<h2 align="center">👋 Hey! I'm GoldenZqqq. 🚀</h2>

<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=36BCF7&center=true&vCenter=true&width=520&lines=AI+Agent+Application+Engineer;RAG+%2B+Tool+Calling+%2B+Evaluation;LangGraph+%C2%B7+LangChain+%C2%B7+AI+SDK+%C2%B7+MCP;Shipping+agents+that+survive+production" alt="Typing SVG" />
</div>

<div align="center">
  <b>AI Agent Application Engineer</b> · Shanghai, China<br/>
  <sub>5 years in product engineering, the last 2 focused on agents that actually ship.</sub>
</div>

<br/>

I build agent systems that hold up outside a demo: retrieval that cites its sources, tools that can't be called carelessly, and evaluations that tell the truth about whether it works.

- 🤖 **Agent engineering** — LangGraph state graphs (conditional edges, checkpointer), LangChain, Vercel AI SDK (`tool` + Zod, `generateObject`, `streamText`, `maxSteps`), MCP servers
- 📚 **RAG that stays honest** — article-level chunking → BGE-M3 → Milvus → BM25 + vector hybrid → rerank; every answer binds to a source or refuses to answer
- 🛡 **Guardrails by default** — JSON Schema tool contracts, idempotency keys, human-in-the-loop for write operations, execution logs you can actually search
- 📏 **Evaluation first** — RAGAS + fixed eval sets, badcase attribution (retrieval vs generation), regression before every ship
- 🎨 **Full-stack hands** — Vue3 / React / TypeScript and Node.js, so the agent ships with a UI people can use, not just an API

<br/>

---

## 🔭 What I'm Building

| Project | What it is |
| :--- | :--- |
| **[GitPulse](https://github.com/GoldenZqqq/GitPulse)** ★15 | Local-first Git work report generator (Tauri 2 + React + Rust). Exposes repository listing, commit search and report drafting as **MCP tools**, so an agent can assemble cross-repo reports and link every conclusion back to a commit. |
| **[Tokember](https://github.com/GoldenZqqq/Tokember)** | Self-hosted ledger for multi-source AI usage and cost — know what your agents actually spend. |
| **[dsh-plugins](https://github.com/GoldenZqqq/dsh-plugins)** · **[dsh-model-collapse](https://github.com/GoldenZqqq/dsh-model-collapse)** | Plugins for the DeepSeek Harness agent runtime: model picker collapse UI, turn-complete notifications, provider-level quick bars. |
| **[cdp](https://github.com/GoldenZqqq/cdp)** ★2 | Fuzzy project switcher for the vibe-coding era. Stop `cd`-ing, start vibing. |

---

## 🧠 How I Build Agents

```text
intent routing → task decomposition → hybrid retrieval (BM25 + vector) → rerank
      → evidence check → generation with citations → refuse when evidence is thin
```

- **Orchestration**: LangGraph state machines for loops and fallbacks; AI SDK for lightweight structured generation; plain code when a framework would be overkill
- **Tools**: one contract per tool (name, description, JSON Schema, error codes), allowlists, timeouts, bounded retries, idempotency, human confirmation on writes
- **Knowledge**: regulations and SOPs chunked at article level with metadata (version, effective date), so answers stay traceable across document revisions
- **Quality**: fixed eval sets covering multi-turn, tool failure, invalid input and authorization edges; tracked success rate, P95 latency and token cost per release

---

## 🛠 Tech Stack

<p>
    <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=chainlink&labelColor=F5F5F5" alt="LangChain" />&nbsp;
    <img src="https://img.shields.io/badge/LangGraph-2E8B57?style=flat&logo=graphql&labelColor=F5F5F5" alt="LangGraph" />&nbsp;
    <img src="https://img.shields.io/badge/Vercel_AI_SDK-000000?style=flat&logo=vercel&labelColor=F5F5F5" alt="AI SDK" />&nbsp;
    <img src="https://img.shields.io/badge/MCP-4B5563?style=flat&labelColor=F5F5F5" alt="MCP" />&nbsp;
    <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&labelColor=F5F5F5" alt="Python" />&nbsp;
    <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&labelColor=F5F5F5" alt="TypeScript" />&nbsp;
    <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&labelColor=F5F5F5" alt="Node.js" />&nbsp;
    <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&labelColor=F5F5F5" alt="FastAPI" />&nbsp;
    <img src="https://img.shields.io/badge/Milvus-00A1EA?style=flat&labelColor=F5F5F5" alt="Milvus" />&nbsp;
    <img src="https://img.shields.io/badge/BGE--M3-8B5CF6?style=flat&labelColor=F5F5F5" alt="BGE-M3" />&nbsp;
    <img src="https://img.shields.io/badge/RAGAS-FF6B35?style=flat&labelColor=F5F5F5" alt="RAGAS" />&nbsp;
    <img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat&logo=postgresql&labelColor=F5F5F5" alt="PostgreSQL" />&nbsp;
    <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&labelColor=F5F5F5" alt="Docker" />&nbsp;
</p>

<p>
    <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat&logo=vuedotjs&labelColor=F5F5F5" alt="Vue.js" />&nbsp;
    <img src="https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&labelColor=F5F5F5" alt="React" />&nbsp;
    <img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&labelColor=F5F5F5&logoColor=000000" alt="Next.js" />&nbsp;
    <img src="https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&labelColor=F5F5F5&logoColor=000000" alt="Rust" />&nbsp;
    <img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat&logo=tauri&labelColor=F5F5F5" alt="Tauri" />&nbsp;
    <img src="https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&labelColor=F5F5F5&logoColor=000000" alt="Three.js" />&nbsp;
</p>

---

## 🌱 Open Source

- **[yudao-ui-admin-vue3](https://github.com/YunaiV/yudao-ui-admin-vue3)** — 97 public commits to the main repository: BPM process models, the process designer and approval pages (Vue3 + Element Plus + Flowable)
- **[GitPulse](https://github.com/GoldenZqqq/GitPulse)** — released v0.1.0 → v0.3.7 with Windows / macOS / Linux packages and online updates

---

## 🧰 Daily Toolkit

<p>
    <img src="https://img.shields.io/badge/Claude_Code-FF6B35?style=flat&logo=anthropic&labelColor=F5F5F5" alt="Claude Code" />&nbsp;
    <img src="https://img.shields.io/badge/Codex-10B981?style=flat&logo=openai&labelColor=F5F5F5" alt="Codex" />&nbsp;
    <img src="https://img.shields.io/badge/Cursor-000000?style=flat&labelColor=F5F5F5" alt="Cursor" />&nbsp;
    <img src="https://img.shields.io/badge/Windsurf-0EA5E9?style=flat&labelColor=F5F5F5" alt="Windsurf" />
</p>

I drive requirement breakdown, code generation, refactoring and test completion with coding agents, and keep my own Skills and workflows for context management and stepwise verification.

---

## 📊 GitHub Stats & Activity

<div align="center">
  <img src="./images/activity-graph.svg" width="100%" alt="GoldenZqqq contribution activity graph" />
</div>

---

<div align="center">
  <img src="./images/bugcat-eat.webp" width="180px" alt="Thanks for visiting!" />

  **Thanks for visiting!** If you're building agents and care about retrieval quality, tool safety or evals — let's talk.

  <sub>📫 zqqq1021@linux.do</sub>
</div>
