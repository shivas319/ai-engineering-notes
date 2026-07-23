# Day 1 — What is an AI Engineer? (AI Engineer vs ML Engineer)

**Date studied:** 2026-07-23
**Roadmap ref:** roadmap.sh/ai-engineer

## Summary

An **AI Engineer** builds products and applications on top of *existing* foundation
models (Claude, GPT, Gemini, open-source LLMs, etc.) rather than training models
from scratch. The job is closer to software engineering than data science: designing
prompts and context, wiring up retrieval (RAG), building agents/tool-use, evaluating
LLM output quality, and shipping a reliable API/product around all of that.

An **ML Engineer** builds and trains models from data. The job sits closer to applied
data science/statistics: feature engineering, model architecture selection, training
loops, hyperparameter tuning, and MLOps (deployment, monitoring, drift detection,
retraining pipelines) for models the team owns end-to-end.

The rough dividing line: an ML Engineer answers *"how do I get a model to learn
this?"*; an AI Engineer answers *"how do I build a great product on a model that
already exists?"* The AI Engineer role only became distinct as its own title around
2023-2024 once foundation models got good enough that most companies stopped
training from scratch and started building on top of APIs instead.

## Key Concepts

- **Training vs. consuming models** — ML Engineers own the training pipeline (data →
  features → model → evaluation → retraining). AI Engineers treat the model as a
  black-box API and focus on everything around it (prompting, retrieval, orchestration).
- **Math/stats depth** — ML Engineering leans heavily on linear algebra, calculus,
  probability, and optimization theory. AI Engineering leans more on software
  architecture, API design, and systems thinking; math is useful but not the daily
  bottleneck.
- **Core skill sets**
  - ML Engineer: Python, PyTorch/TensorFlow, scikit-learn, data pipelines, feature
    stores, model evaluation metrics (precision/recall/F1/AUC), MLOps tooling
    (MLflow, Kubeflow, SageMaker).
  - AI Engineer: LLM APIs (Anthropic, OpenAI, Gemini), prompt engineering, RAG
    (embeddings + vector DBs), agent frameworks (LangChain, LlamaIndex, LangGraph,
    CrewAI), evaluation/observability tooling (LangSmith, Ragas, DeepEval, LangFuse),
    backend API development (FastAPI/Flask), streaming responses.
- **Typical deliverables**
  - ML Engineer: a trained model + serving pipeline + monitoring dashboards for
    drift/performance (e.g., a fraud-detection model, a recommendation ranker, a
    forecasting model).
  - AI Engineer: a chatbot, copilot, RAG-powered search/assistant, or autonomous
    agent — usually shipped as a product feature with a UI or API.
- **When you actually need an ML Engineer instead of an AI Engineer**: computer
  vision, recommendation systems, time-series forecasting, fraud/anomaly detection,
  or any case where no existing foundation model solves the problem well enough and
  custom training is required.
- **Overlap** — both roles need solid software engineering fundamentals (Python, git,
  testing, APIs, cloud deployment). On many teams the same person does both,
  especially at smaller companies. Evaluation mindset (rigorously measuring model/
  system output quality) is shared by both roles, just applied to different things
  (model metrics vs. end-to-end task success/hallucination rate).
- **Career signal for 2026** — most new LLM-application hiring is under the "AI
  Engineer" title; "ML Engineer" postings skew toward teams with genuine custom
  model needs (search ranking, fraud, vision, personalization at scale).

## Code / POC

Not applicable — conceptual/definitional topic, no hands-on build for Day 1.

## Open Questions / Gaps

- Revisit after Day 9-13 (OpenAI API basics + first hands-on chat app) to see how
  the "AI Engineer builds on top of models" idea feels in practice.
- Revisit after Month 3 (agents) to compare how much of the agent-building work
  still resembles traditional software engineering vs. how much needs ML-style
  evaluation rigor.

## Resources

- roadmap.sh/ai-engineer
