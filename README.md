# AI Engineering Notes

Personal notes, POCs, and code examples from working through an AI Engineering
upskilling roadmap (based on roadmap.sh's `ai-engineer`, `prompt-engineering`,
and `ai-agents` tracks).

## Structure

```
notes/
  TEMPLATE.md               # copy this for each new topic note
  month-1-foundations/      # Days 1-28: LLM basics, pre-trained models, safety, open source
  month-2-prompting-rag/    # Days 29-63: prompt engineering, embeddings, RAG
  month-3-agents/           # Days 64-91: agents, MCP, evaluation, security
code/
  pocs/                     # small end-to-end proof-of-concepts per hands-on project
  examples/                 # focused code snippets illustrating a single concept
ROADMAP.md                  # checklist tracker mirroring the full roadmap
```

## Workflow

1. Study a topic from `ROADMAP.md`.
2. Copy `notes/TEMPLATE.md` into the right month folder, named `day-XX-topic-slug.md`.
3. If the topic has a hands-on project, build it under `code/pocs/<topic-slug>/` (bigger,
   runnable projects) or `code/examples/<topic-slug>/` (short standalone snippets).
4. Check off the day in `ROADMAP.md` and link to the note/code from there if useful.
5. Commit and push.
