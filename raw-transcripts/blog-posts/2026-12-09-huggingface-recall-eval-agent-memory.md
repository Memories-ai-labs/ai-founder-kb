# Can Your Agent's Memory Find the Answer? Introducing recall-eval
# URL: https://huggingface.co/blog/recall-eval
# Date: 2026-12-09
# Source: Hugging Face Blog

Author: David Corvoysier (dacorvo)

## Summary

Introduces `huggingface/recall-eval`, a benchmark for measuring how well memory tools retrieve answers from real coding-agent transcripts. Built because LongMemEval uses chat histories, while coding-agent sessions are mostly tool calls and tool results. Created to help improve their memory tool, funes.

**Dataset:** 676 questions across six sets in English, Chinese, and Portuguese.
- Four sets from published coding-agent transcripts
- Two from ShareGPT chats (chat-only control)

**Question types:** "decision," "investigation," or "verdict." Ground truth includes restatements of each answer.

**Scoring metrics:** hit@1, hit@5, found@8, and MRR, along with median reply size (to prevent dumping whole transcripts).

**Baselines:** BM25 and BM25 with cross-encoder reranker. On coding-agent transcripts, BM25 misses the answer for 19–33% of questions.

**funes 1.14.0 results:** 82–92% found@8 on coding-agent sets, 98–99% on ShareGPT. Gains from hybrid search, exchange framing, reranking, and equal pool shares per block type.
