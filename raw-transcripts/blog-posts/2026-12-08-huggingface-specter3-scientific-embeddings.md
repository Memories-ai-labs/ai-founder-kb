# SPECTER3: Embeddings for scientific search and patent retrieval
# URL: https://huggingface.co/blog/allenai/specter3
# Date: 2026-12-08
# Source: Hugging Face Blog (by Allen AI / Ai2)

Author: Kyle Wiggers (Ai2Comms)

## Summary

Ai2 introduces SPECTER3, a family of embedding models for scientific papers and patents, along with SPECTER-Bench (datasets and tasks for training and evaluating search and patent retrieval).

**Models:** Four models ranging from ~270M to 4B parameters. Fine-tuned from Microsoft's Harrier models, Octen-Embedding-4B, and Perplexity's pplx-embed-v2-late-0.6b. Includes a late-interaction variant that matches parts of queries to parts of documents.

**Improvements over SPECTER2:**
- Reads documents up to 32,000 tokens (vs. 512)
- Uses task instructions instead of adapters
- Trained on real research queries, citations, clicks, and patents

**SPECTER-Bench:** 11 training tasks, 28 development sets, 54 test sets. False negatives filtered using BM25, a cross-encoder, and an LLM, plus distillation from a reranker.

**Results:**
- SPECTER3-base: 0.828 nDCG@10 average in ranking (vs. 0.721 for SPECTER2)
- SPECTER3-large: highest recall among embedding models tested
- Models hold up under compression

**Limitations:** Performance varies by task; SPECTER3-large still trails its reranker teacher on held-out tasks; shorter embeddings can reduce retrieval quality.

Technical report: https://allenai.org/papers/specter3
