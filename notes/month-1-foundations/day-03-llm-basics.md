# Day 3 — LLM Basics

**Date studied:** 2026-07-23
**Roadmap ref:** roadmap.sh/prompt-engineering

## Summary

A Large Language Model (LLM) is a neural network trained to predict the next token
(word-piece) in a sequence of text, given everything that came before it. That single
objective — next-token prediction over massive amounts of text — turns out to be
enough to make the model implicitly learn grammar, facts, reasoning patterns, and
style. Everything an LLM does (chatting, coding, summarizing) is this same mechanism
applied one token at a time; there's no separate "understanding" module — the
appearance of understanding emerges from next-token prediction at huge scale.

## Key Concepts

### The core mechanism

- **Tokenization** — text is split into tokens (roughly word-pieces, not always full
  words — e.g. "unbelievable" might become "un" + "believ" + "able"). The model
  never sees raw text, only sequences of token IDs.
- **Embeddings** — each token ID is mapped to a vector of numbers (its embedding),
  which captures some of its meaning in a way the model can do math on.
- **Transformer architecture** — the model is a stack of layers built around
  *self-attention*: for every token, the model computes how much every other token
  in the context should influence it. This is what lets the model track meaning
  across long spans of text (e.g., resolving "it" back to a noun from 200 words ago).
- **Autoregressive generation** — the model predicts one token at a time. Each new
  token is appended to the input, and the model runs again to predict the next one.
  This is why LLMs "type" their answer — it's not a stylistic choice, it's literally
  how inference works.
- **Context window** — the maximum number of tokens (input + output combined) the
  model can process at once. Anything outside this window doesn't exist to the model.

### Training stages

1. **Pre-training** — next-token prediction over a huge, broad text corpus (web
   pages, books, code). This is where most of the model's raw knowledge and language
   ability comes from. Produces a "base model" — good at continuing text, but not
   good at following instructions or being a helpful assistant.
2. **Fine-tuning / instruction-tuning** — training the base model further on
   examples of (instruction → good response) pairs, teaching it to behave like an
   assistant rather than a text-completer.
3. **RLHF / preference tuning** — the model's outputs are ranked by humans (or
   another model) for helpfulness/harmlessness, and the model is further adjusted
   to prefer outputs humans rate highly. This is what turns a raw instruction-tuned
   model into something like Claude/ChatGPT.

### Why this explains common LLM behaviors

- **Hallucination** — the model is always predicting "plausible next token," not
  "verified true fact." When it doesn't know something, it can still produce fluent,
  confident-sounding text that's wrong, because fluency and correctness are not the
  same optimization target.
- **Sensitivity to phrasing** — since output is a probability distribution over next
  tokens conditioned on the exact input, small wording changes can shift outputs
  meaningfully (this is the whole basis for prompt engineering, coming up Day 29+).
- **No persistent memory between calls** — the model only "knows" what's inside its
  current context window. Anything from a previous conversation must be re-supplied
  as input text (this is why agent memory, Day 71-73, has to be engineered
  separately).
- **Base model vs. chat model** — this is why using a raw base model for a chatbot
  feels broken (it just continues text rather than answering), while an
  instruction-tuned + RLHF'd model like Claude behaves like an assistant.

## Code / POC

None — conceptual foundation day. Will apply this understanding starting Day 9-13
(OpenAI API basics + first hands-on chat app).

## Open Questions / Gaps

- Revisit "context window" concretely once Managing Tokens (Day 12) is covered —
  want to see real token counts for a chat conversation, not just the concept.
- Revisit hallucination once RAG (Day 57+) is covered, to understand how retrieval
  reduces (but doesn't eliminate) this failure mode.

## Resources

- roadmap.sh/prompt-engineering
