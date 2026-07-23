# Day 4 — Common Terminology I (tokens, context window, hallucination, weights/parameters)

**Date studied:** 2026-07-24
**Roadmap ref:** roadmap.sh/prompt-engineering

## Summary

Four terms that show up constantly once you start working with LLMs day-to-day:
tokens (the unit the model actually processes), context window (how much it can
process at once), hallucination (its main failure mode), and weights/parameters
(what the model actually *is*, physically, on disk). Day 3 touched all of these at
a conceptual level — this day is about pinning down precise, practical definitions
since they directly affect cost, design, and debugging decisions.

## Key Concepts

### Tokens

- A token is a chunk of text — often a word-piece, not a whole word. Rough rule of
  thumb for English: **~4 characters ≈ 1 token**, or ~0.75 tokens per word.
- Both **input** (prompt, system message, chat history, retrieved context) and
  **output** (the response) consume tokens, and both count toward the context
  window and toward billing.
- Different model providers use different tokenizers, so the same text can produce
  a different token count depending on the model — token counts are not portable
  across providers.
- Practical impact: token count = both **cost** (API pricing is per-token) and
  **latency** (more tokens to generate = more time), which is why token management
  (Day 12) is its own topic.

### Context window

- The maximum number of tokens (input + output combined) a model can handle in a
  single request. If the conversation history + retrieved documents + system prompt
  + expected output exceeds this, something has to be cut, summarized, or rejected.
- A larger context window doesn't mean the model *uses* all of it equally well —
  models are often noticeably better at attending to the start/end of a long context
  than the exact middle (sometimes called the "lost in the middle" effect). Long
  context isn't a free substitute for good retrieval/chunking.
- Directly determines how much conversation history or retrieved RAG content you
  can stuff into a single call before needing to truncate/summarize.

### Hallucination

- The model generating fluent, confident, plausible-sounding output that is
  factually wrong or unsupported by any real source.
- Root cause ties back to Day 3: the model is optimizing for "plausible next
  token," not "verified true statement" — fluency and correctness are different
  targets that usually correlate but sometimes don't.
- Common triggers: asking about very recent events (past training cutoff), very
  niche/low-frequency facts, or forcing an answer when the honest answer is "I
  don't know."
- Mitigations (previewed, covered in depth later): RAG to ground answers in real
  retrieved documents (Day 57+), asking the model to cite sources, lower
  temperature for factual tasks, explicit "say I don't know if unsure" instructions,
  human review for high-stakes outputs.

### Weights / parameters

- A model's **parameters** (also called **weights**) are the numbers learned during
  training that define the network — literally millions/billions of floating-point
  values inside the transformer's layers (attention weights, feed-forward layer
  weights, embedding tables, etc.).
- "Parameters" and "weights" are used interchangeably in casual conversation;
  technically "weights" are the specific learned values, "parameters" is the
  broader term for all learnable values (weights + biases), but in practice people
  say "a 70B-parameter model" and "the model's weights" to mean the same thing.
- Model size (parameter count, e.g. 8B, 70B, 400B+) roughly correlates with
  capability but not perfectly — training data quality/quantity and technique
  matter enormously too.
- **Open-weight models** (e.g. many Hugging Face models, Llama family) ship the
  actual parameter files so you can download and run them yourself (see Day 20-26,
  Ollama). **Closed models** (Claude, GPT) only expose an API — the weights
  themselves are never released.
- **Quantization** (mentioned here, detailed later) — compressing weights to lower
  precision (e.g. 16-bit → 4-bit) to shrink model size/memory footprint at some
  cost to quality, which is how large open models become runnable on consumer
  hardware locally.

## Code / POC

None yet — will connect concretely to tokens/context window once Day 12 (Managing
Tokens) is covered with an actual tokenizer tool.

## Open Questions / Gaps

- Want to see real numbers: run the same paragraph through OpenAI's tokenizer vs.
  Anthropic's tokenizer and compare token counts (revisit Day 12).
- Want a concrete "lost in the middle" example — construct a long-context test
  once RAG pipelines are being built (Day 57+).

## Resources

- roadmap.sh/prompt-engineering
- platform.openai.com/tokenizer
