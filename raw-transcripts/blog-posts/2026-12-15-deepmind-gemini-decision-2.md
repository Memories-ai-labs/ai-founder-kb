# Gemini Decision 2: A frontier decision model
# URL: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
# Date: 2026-12-15
# Source: Google DeepMind

## Summary

Gemini Decision 2 is Google's latest decision model. Instead of generating text token by token, it takes inputs (text, images, audio, video, PDFs) alongside fixed questions and returns probability scores for each option in one step.

**Key specs:**
- **Benchmark:** Ties for #1 on Artificial Analysis Decision Index (score: 79)
- **Latency:** 120–170ms end-to-end API latency
- **Pricing:** $0.10/1M input tokens; no output-token charges
- **Context:** 256K token documents in a single request
- **Availability:** Gemini Decisions API in Google AI Studio; public preview in Gemini for business

**Use cases:**
- Yes/no, multiple-choice, and rubric-scoring tasks
- Answers many questions about the same input in milliseconds

**Integrations:** LangChain, LiteLLM, OpenRouter

**Production deployments:** YouTube (content quality signals), Google Shopping (offer ranking)

**Significance:** Decision models represent a category shift from generation to classification/scoring; enables low-latency quality checks at scale in AI pipelines. Gemini Decision 2 sets a new frontier benchmark on specialized reasoning at inference speeds previously only achievable with specialized classifiers.
