# Day 2 — Role of an AI Engineer (Frontend/Backend/Full-Stack impact)

**Date studied:** 2026-07-23
**Roadmap ref:** roadmap.sh/ai-engineer

## Summary

Unlike a traditional "backend engineer" or "frontend engineer" title, **AI Engineer**
describes a layer of work (building on top of foundation models) that can sit at
any point in the stack. What makes the role distinct isn't which side of the stack
you're on — it's that the "feature" you're building has a probabilistic, non-deterministic
core (the model), which changes both how you design the product and how backend/
frontend responsibilities need to cooperate.

## Key Concepts

### Impact on product development

- **Non-determinism changes UX design.** A normal CRUD feature returns the same
  output for the same input. An LLM feature doesn't — so products need designs for
  uncertainty: showing citations/sources, confidence signals, "regenerate" buttons,
  graceful fallback when the model refuses or hallucinates.
- **New UX patterns specific to AI products** — streaming token-by-token responses,
  showing an agent's intermediate reasoning/tool calls, human-in-the-loop approval
  steps before an agent takes a risky action, thumbs-up/down feedback capture for
  future evaluation or fine-tuning data.
- **Cost and latency become product constraints.** Every response has a real dollar
  cost (tokens) and real latency (seconds, not milliseconds). This pushes engineering
  decisions like model routing (cheap model for easy requests, expensive model for
  hard ones), response caching, and streaming specifically to hide latency from the
  user.
- **Faster iteration loop.** Prompts can often change like config, not code — teams
  build internal tools for prompt experimentation/versioning/A-B testing separate
  from a full deploy cycle (ties back to Day 49's prompt-library project).

### Backend-side responsibilities

- Orchestration logic (the agent loop / RAG pipeline glue code)
- Tool/function implementations the model can call
- Guardrails & moderation (blocking unsafe input/output)
- Caching, rate-limiting, retry/backoff around the LLM API
- Logging & tracing for evaluation and debugging (what prompt → what output → was
  it good?)
- Per-request cost/token tracking

### Frontend-side responsibilities

- Rendering streamed tokens as they arrive (not waiting for the full response)
- Chat/conversation state and history management
- Displaying sources/citations from a RAG pipeline
- Loading states and perceived-latency tricks (typing indicators, skeleton UI)
- Error and fallback UI for refusals, timeouts, or low-confidence answers
- Capturing user feedback signals (thumbs up/down, edits, regenerate clicks)

### Full-stack reality

- At startups/small teams, AI features are usually owned end-to-end by one person,
  because backend and frontend are tightly coupled here — e.g., streaming requires
  both sides coordinated, and an agent's live tool-call state needs to be reflected
  in the UI in real time. This is why "AI Engineer" is so often a full-stack role in
  practice, even when the company also has separate frontend/backend teams for the
  rest of the product.

## Code / POC

None yet — will connect to this once Day 13 (hands-on chat app) and Day 3 of the
add-on list (Streaming Responses) are built; that project is the natural place to
demonstrate the frontend/backend split described here.

## Open Questions / Gaps

- Want a concrete example of "model routing" (cheap vs expensive model per request)
  in a real pipeline — revisit once Agent Frameworks (Days 82-83) are covered.
- Want to see what a citation/source-display UI actually looks like in code —
  revisit during the RAG hands-on project (Day 62-63).

## Resources

- roadmap.sh/ai-engineer
