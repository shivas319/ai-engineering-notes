# AI Engineering Roadmap Tracker

Mirrors the "AI Engineering Roadmap" tab of the master spreadsheet. Check off each
day as you complete it, and create the matching note file in `notes/<month-folder>/`
using `notes/TEMPLATE.md` (e.g. `notes/month-1-foundations/day-01-what-is-an-ai-engineer.md`).

## Month 1 — Foundations, Pre-trained Models, Safety, Open Source (Days 1-28)

- [x] Day 1 — What is an AI Engineer? (AI Engineer vs ML Engineer) — [notes](notes/month-1-foundations/day-01-what-is-an-ai-engineer.md)
- [x] Day 2 — Role of an AI Engineer (Frontend/Backend/Full-Stack impact) — [notes](notes/month-1-foundations/day-02-role-of-an-ai-engineer.md)
- [x] Day 3 — LLM Basics — [notes](notes/month-1-foundations/day-03-llm-basics.md)
- [x] Day 4 — Common Terminology I (tokens, context window, hallucination, weights/parameters) — [notes](notes/month-1-foundations/day-04-common-terminology-1.md)
- [ ] Day 5 — Common Terminology II (fine-tuning vs prompting, RAG, agents, prompt injection, AI vs AGI)
- [ ] Day 6 — Popular AI Models I (OpenAI, Anthropic Claude, Google Gemini)
- [ ] Day 7 — Popular AI Models II (Azure AI, AWS Sagemaker, Hugging Face, Mistral, Cohere)
- [ ] Day 8 — Pre-trained Models (benefits, limitations, considerations)
- [ ] Day 9 — OpenAI Platform & API (Chat Completions basics)
- [ ] Day 10 — OpenAI Playground (hands-on prompt writing)
- [ ] Day 11 — Fine-Tuning fundamentals
- [ ] Day 12 — Managing Tokens (max tokens, counting, pricing)
- [ ] Day 13 — Hands-on Project: simple chat app using the OpenAI API
- [ ] Day 14 — Review & Practice (Week 1-2 recap)
- [ ] Day 15 — AI Safety & Ethics
- [ ] Day 16 — Prompt Injection Attacks (how they work)
- [ ] Day 17 — Bias, Fairness & Privacy
- [ ] Day 18 — Adversarial Testing, OpenAI Moderation API
- [ ] Day 19 — Safety Best Practices
- [ ] Day 20 — Open Source AI (open vs closed models)
- [ ] Day 21 — Hugging Face Hub
- [ ] Day 22 — Hugging Face Tools (tasks & Inference SDK)
- [ ] Day 23 — Transformers.js (browser-based inference)
- [ ] Day 24 — Ollama (running open source models locally)
- [ ] Day 25 — Ollama SDK (hands-on integration)
- [ ] Day 26 — Hands-on Project: run and query a local LLM with Ollama
- [ ] Day 27 — Review Month 1
- [ ] Day 28 — Buffer/Catch-up Day

## Month 2 — Prompt Engineering, Embeddings, RAG (Days 29-63)

- [ ] Day 29 — Prompt Engineering Intro
- [ ] Day 30 — Sampling Parameters (Temperature, Top-K, Top-P)
- [ ] Day 31 — Output Controls (max tokens, stop sequences)
- [ ] Day 32 — Repetition Penalties (frequency & presence)
- [ ] Day 33 — Zero-Shot Prompting
- [ ] Day 34 — Few-Shot Prompting
- [ ] Day 35 — System/Role/Contextual Prompting
- [ ] Day 36 — Step-back Prompting
- [ ] Day 37 — Chain of Thought (CoT)
- [ ] Day 38 — Self-Consistency Prompting
- [ ] Day 39 — Tree of Thoughts (ToT)
- [ ] Day 40 — ReAct Prompting intro
- [ ] Day 41 — Automatic Prompt Engineering
- [ ] Day 42 — Hands-on Practice: test each prompting technique
- [ ] Day 43 — Prompting Best Practices I
- [ ] Day 44 — Prompting Best Practices II
- [ ] Day 45 — Prompt Injection Defense
- [ ] Day 46 — Structured Outputs (JSON, XML, Markdown, CSV)
- [ ] Day 47 — Prompt Debiasing & Ensembling
- [ ] Day 48 — LLM Evaluation (self-eval & calibration)
- [ ] Day 49 — Hands-on Project: personal prompt library with versioning
- [ ] Day 50 — Embeddings Basics
- [ ] Day 51 — Embedding Use Cases
- [ ] Day 52 — OpenAI Embeddings API
- [ ] Day 53 — Open-Source Embeddings (Sentence Transformers)
- [ ] Day 54 — Vector Databases I (Chroma, Pinecone, Weaviate, FAISS)
- [ ] Day 55 — Vector Databases II (LanceDB, Qdrant, Supabase, MongoDB Atlas)
- [ ] Day 56 — Hands-on Project: similarity search with Chroma or FAISS
- [ ] Day 57 — RAG Fundamentals (use cases, RAG vs Fine-tuning)
- [ ] Day 58 — Chunking strategies
- [ ] Day 59 — RAG Pipeline: Embedding & Storage
- [ ] Day 60 — RAG Pipeline: Retrieval
- [ ] Day 61 — RAG Pipeline: Generation
- [ ] Day 62 — Implementing RAG (SDK, no framework)
- [ ] Day 63 — Implementing RAG (Frameworks: LangChain / LlamaIndex)

## Month 3 — Agents, MCP, Evaluation, Security (Days 64-91)

- [ ] Day 64 — LLM Fundamentals Recap (transformers, tokenization, context windows)
- [ ] Day 65 — AI Agents Intro (agents & tools)
- [ ] Day 66 — Agent Loop I (perception/input, reason & plan)
- [ ] Day 67 — Agent Loop II (acting/tool invocation, observation & reflection)
- [ ] Day 68 — Agent Use Cases
- [ ] Day 69 — Tools/Actions (definitions, schemas, error handling)
- [ ] Day 70 — Examples of Tools (search, code execution, DB, APIs, messaging, filesystem)
- [ ] Day 71 — Agent Memory Basics
- [ ] Day 72 — Maintaining Memory (vector DB/SQL/custom, episodic vs semantic)
- [ ] Day 73 — Memory Management (profile storage, summarization, forgetting)
- [ ] Day 74 — Agent Architectures I (ReAct)
- [ ] Day 75 — Agent Architectures II (CoT & RAG agent)
- [ ] Day 76 — Agent Architectures III (Planner-Executor, DAG, ToT)
- [ ] Day 77 — Model Context Protocol (MCP) — hosts, clients, servers
- [ ] Day 78 — MCP Deep Dive (building servers, deployment modes)
- [ ] Day 79 — Building Agents Manually (direct API calls, agent loop)
- [ ] Day 80 — Output Parsing & Error Handling
- [ ] Day 81 — Native Function Calling (OpenAI, Gemini, Assistants API)
- [ ] Day 82 — Agent Frameworks I (LangChain & LlamaIndex)
- [ ] Day 83 — Agent Frameworks II (Haystack, AutoGen, CrewAI, Anthropic Tool Use)
- [ ] Day 84 — Hands-on Project: simple working agent using a framework
- [ ] Day 85 — Evaluation & Testing (metrics, unit testing tools)
- [ ] Day 86 — Testing & Evaluation Tools (LangSmith/Ragas/DeepEval, human-in-the-loop)
- [ ] Day 87 — Debugging & Monitoring (structured logging & tracing)
- [ ] Day 88 — Observability Tools (LangSmith, Helicone, LangFuse, openllmetry)
- [ ] Day 89 — Security & Ethics (prompt injection/jailbreaks, tool sandboxing)
- [ ] Day 90 — Privacy & Guardrails (PII redaction, bias/toxicity guardrails, red-teaming)
- [ ] Day 91 — Capstone Project: complete RAG-powered AI agent end-to-end

## Software Engineering Add-ons (gaps identified in review, not in original day count)

- [ ] Python for AI Apps (async/await, Pydantic, type hints)
- [ ] Serving an API (FastAPI/Flask backend for RAG/agents)
- [ ] Streaming Responses (SSE / WebSockets)
- [ ] Robust Error Handling in Code (retries, backoff, rate-limit handling)
- [ ] Document Ingestion & Parsing for RAG (PDF/HTML parsing, unstructured.io)
- [ ] LangGraph (stateful multi-agent workflows)
- [ ] Testing with Mocked LLM Calls (pytest + mocking)
- [ ] Docker & Basic Deployment
- [ ] Secrets & Config Management (.env, python-dotenv)
- [ ] Hands-on Fine-Tuning (LoRA/PEFT or OpenAI fine-tuning API)
