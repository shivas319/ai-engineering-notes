# AI Engineering — Project Ladder

10 complex, portfolio-grade projects. Ordered by increasing complexity; each reuses
skills/code from earlier ones. Collectively they cover the full roadmap (Days 1-91
plus the software-engineering add-ons).

**Workflow for each project (do this when you pick one up):**
1. Write **Functional Requirements** (what it does) and **Non-Functional Requirements**
   (latency, cost, scalability, security, observability, reliability).
2. Apply a **system design framework** to the design problem (e.g. requirements →
   API contract → data model → component diagram → data flow → bottlenecks →
   trade-offs).
3. Break the project into **features/tickets**, each scoped to a specific use case.
4. Each ticket maps to **one or more AI Engineering roadmap topics** — you learn the
   topic by implementing the ticket, then write the note.

Each project lives in `code/pocs/<project-slug>/` with its own README, requirements
doc, and ticket breakdown.

---

## 1. Multi-Provider Conversational AI Platform

**Pitch:** A chat backend + CLI that talks to multiple LLM providers (Claude, OpenAI,
local via Ollama) behind one interface, with streaming, persistent conversation
memory, token budgeting, and per-request cost tracking.

**Why it's complex:** provider abstraction layer, real-time token streaming, context-
window management (truncation/summarization when history overflows), cost/latency
accounting, graceful fallback when a provider errors or rate-limits.

**Roadmap coverage:** LLM basics, tokens & context window (D3-4), popular models
(D6-7), Chat Completions/Messages API (D9), managing tokens (D12), sampling params &
output controls (D30-32) + add-ons: async/await, Pydantic, FastAPI, streaming (SSE),
error handling/retries, secrets management.

---

## 2. Prompt Engineering IDE + Evaluation Harness

**Pitch:** A tool to author, version, and A/B-test prompts against a dataset of test
cases, scoring outputs automatically (including LLM-as-judge), with regression
detection when a prompt change makes things worse.

**Why it's complex:** prompt versioning/diffing, running the same input across many
prompting strategies, structured-output validation, an eval scoring pipeline, an
LLM-as-judge that is itself prompt-engineered, statistical comparison of variants.

**Roadmap coverage:** all prompting techniques — zero/few-shot, system/role, CoT,
self-consistency, ToT, ReAct, step-back, APE (D33-41); best practices & injection
defense (D43-45); structured outputs (D46); debiasing/ensembling (D47); LLM
evaluation (D48); prompt library w/ versioning (D49) + add-on: testing with mocked
LLM calls.

---

## 3. Enterprise RAG Knowledge Base

**Pitch:** Production-grade "chat with your documents" — ingests mixed formats
(PDF/HTML/DOCX/Markdown), chunks intelligently, indexes into a vector DB, retrieves
with hybrid search + reranking, and answers with inline citations.

**Why it's complex:** multi-format ingestion & cleaning, chunking-strategy trade-offs,
hybrid (semantic + keyword) retrieval, reranking, citation/source attribution,
incremental re-indexing when documents change, handling "answer not in the docs."

**Roadmap coverage:** embeddings basics & use cases (D50-51), embeddings APIs
(D52-53), vector DBs (D54-55), similarity search (D56), RAG fundamentals & RAG-vs-
finetune (D57), chunking (D58), full RAG pipeline — embed/store/retrieve/generate
(D59-61), RAG via SDK & frameworks (D62-63) + add-on: document ingestion & parsing.

---

## 4. Autonomous Research Agent

**Pitch:** An agent that, given a research question, plans sub-questions, uses tools
(web search, page scraping, a code/REPL tool, a calculator), reflects on findings,
and produces a cited report — running its own multi-step loop until done.

**Why it's complex:** the full agent loop (reason → act → observe → reflect), robust
tool definitions with schemas & error handling, output parsing from unreliable model
text, loop-termination logic, guarding against runaway/infinite loops and cost blowups.

**Roadmap coverage:** agents & tools intro (D65), agent loop I/II (D66-67), agent use
cases (D68), tools/actions & examples (D69-70), ReAct architecture (D74), building
agents manually (D79), output parsing & error handling (D80), native function calling
(D81).

---

## 5. Multi-Agent Orchestration Pipeline

**Pitch:** A team of specialized agents collaborating on a non-trivial deliverable
(e.g. a "software team": planner → coder → reviewer → tester; or a "content studio":
researcher → writer → editor → fact-checker), coordinated by an orchestrator with
shared state — and backed by a **first-class long-term memory subsystem** so the
team remembers prior runs, user preferences, and accumulated knowledge across
sessions.

**Why it's complex:** orchestration patterns (planner-executor, DAG of agents),
inter-agent communication & shared memory/state, handling partial failures in a
multi-step graph, deciding sequential vs parallel execution, avoiding compounding
errors across agents — plus a persistent memory layer with real trade-offs
(what to store, how to retrieve it, when to forget).

**Memory ticket cluster (first-class, learn D71-73 deliberately here):**
- **Short-term memory** — within-prompt conversation/turn history and how it's
  passed between agents in a single run.
- **Long-term persistent store** — back memory with a vector DB (semantic recall) +
  SQL/structured store (facts, user profile); design the schema and retrieval query.
- **Episodic vs semantic memory** — separate "what happened in run X" (episodic)
  from "durable facts/preferences the system knows" (semantic), and store/retrieve
  each differently.
- **User-profile memory** — persist stable facts about the user across sessions and
  inject the relevant ones into context.
- **Summarization & compression** — compress old episodes into summaries instead of
  storing raw transcripts, to stay within context/cost budgets.
- **Forgetting / aging policy** — a strategy (recency, relevance, TTL) for pruning or
  down-weighting stale memories so the store doesn't grow unbounded or poison recall.

**Roadmap coverage:** agent memory basics — short vs long-term (D71), maintaining
memory — within-prompt / vector DB / SQL / custom, episodic vs semantic (D72), memory
management — user-profile storage, summarization/compression, forgetting/aging (D73);
agent architectures — ReAct, CoT+RAG, planner-executor/DAG/ToT (D74-76), agent
frameworks (D82-83), build an agent w/ a framework (D84) + add-on: LangGraph.

> The long-term memory subsystem built here is reused and integrated in the Capstone
> (Project 10), where it must work end-to-end alongside RAG, tools, and guardrails.

---

## 6. Model Context Protocol (MCP) Server + Host

**Pitch:** Build a real MCP server that exposes tools and resources (e.g. wrapping a
database, a filesystem, or an internal API), then connect it to an MCP host so an
agent can use it — including both local and remote/cloud deployment modes.

**Why it's complex:** implementing the MCP spec (hosts/clients/servers), designing
clean tool & resource schemas, auth/permissioning, transport (stdio vs HTTP/SSE),
and packaging for both local-desktop and remote deployment.

**Roadmap coverage:** MCP hosts/clients/servers (D77), MCP deep dive — building
servers, core components, deployment modes (D78). (Naturally extends Projects 4-5 by
giving your agents real, reusable tools.)

---

## 7. Guardrailed AI Customer-Support Agent

**Pitch:** A support agent combining RAG (Project 3) + tool-use (Project 4) with a
full safety layer: input/output moderation, PII detection & redaction, prompt-
injection defense, and human-in-the-loop escalation for risky actions.

**Why it's complex:** layering guardrails around a non-deterministic core, PII
redaction pipelines, adversarial/red-team testing your own agent, injection defense
that survives real attack strings, escalation logic & audit logging.

**Roadmap coverage:** AI safety & ethics (D15), prompt injection attacks (D16), bias/
fairness/privacy (D17), adversarial testing & moderation (D18), safety best practices
(D19), prompt-injection defense (D45), security & ethics for agents (D89), privacy &
guardrails / PII redaction / red-teaming (D90).

---

## 8. LLM Observability & Evaluation Platform

**Pitch:** A dashboard + backend that traces every LLM call across your other
projects — logging prompts, responses, tokens, latency, and cost — runs scheduled
eval suites, and flags quality regressions or drift over time.

**Why it's complex:** distributed tracing across an agent's many calls, structured
logging schema, cost/latency aggregation dashboards, automated eval pipelines, drift
detection, integrating an observability SDK (LangSmith/Langfuse) vs building your own.

**Roadmap coverage:** evaluation & testing / metrics / unit testing tools (D85),
testing & eval tools — LangSmith/Ragas/DeepEval, human-in-the-loop (D86), debugging &
monitoring / structured logging & tracing (D87), observability tools — LangSmith,
Helicone, Langfuse, openllmetry (D88).

---

## 9. Local & Open-Source Model Serving + Fine-Tuning Pipeline

**Pitch:** Run open-weight models locally (Ollama / Hugging Face), fine-tune one on a
custom dataset with LoRA/PEFT, quantize it to run on your hardware, and benchmark it
against a closed API model on your own eval set (reuses Project 2/8).

**Why it's complex:** open vs closed trade-offs, the Hugging Face + Ollama toolchains,
an actual fine-tuning run (data prep → training → eval), quantization for local
serving, serving the model behind an API, honest cost/quality benchmarking.

**Roadmap coverage:** pre-trained models (D8), fine-tuning fundamentals (D11), open-
source AI (D20), Hugging Face hub/tools/Transformers.js (D21-23), Ollama & SDK
(D24-26) + add-ons: hands-on fine-tuning (LoRA/PEFT), Docker.

---

## 10. Capstone — Production AI Agent Product (Deployed)

**Pitch:** A complete, deployed product that combines everything: a RAG-powered,
multi-agent assistant with the **long-term memory subsystem from Project 5** (now
integrated end-to-end so it remembers users across sessions in production), tools
(via your MCP server), guardrails, observability, and streaming UI — containerized
and running on a cloud host with CI/CD.

**Why it's complex:** this is integration at scale — every subsystem from Projects
1-9 working together reliably, plus the production concerns none of them fully
covered alone: deployment, containerization, CI/CD, end-to-end reliability, real
cost/latency budgets under load.

**Roadmap coverage:** capstone (D91) + integrates D64-91 + add-ons: Docker &
deployment, plus ties back to serving an API and streaming from Project 1.

---

## Roadmap coverage map (quick check)

| Roadmap area | Covered by project(s) |
| --- | --- |
| LLM basics, tokens, context, models (D1-9,12) | 1 |
| Fine-tuning, open source, HF, Ollama (D8,11,20-26) | 9 |
| Safety, ethics, injection, guardrails (D15-19,45,89-90) | 7 |
| Prompt engineering + evaluation (D29-49) | 2 |
| Embeddings, vector DBs, RAG (D50-63) | 3 |
| Agents, tools, loop, function calling (D64-84) | 4, 5 |
| Agent memory — short/long-term, episodic/semantic, profiles, forgetting (D71-73) | 5 (first-class), integrated in 10; short-term also in 1 |
| Agent architectures (D74-76) | 5 |
| MCP (D77-78) | 6 |
| Eval, observability, monitoring (D85-88) | 8 |
| Capstone / deployment (D91) | 10 |
| Add-ons: async, FastAPI, streaming, errors, secrets | 1 |
| Add-ons: doc parsing | 3 |
| Add-ons: LangGraph | 5 |
| Add-ons: testing/mocking | 2 |
| Add-ons: fine-tuning, Docker | 9, 10 |
