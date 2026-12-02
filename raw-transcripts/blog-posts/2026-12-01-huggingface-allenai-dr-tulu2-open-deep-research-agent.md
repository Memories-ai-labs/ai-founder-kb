# Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments
# URL: https://huggingface.co/blog/allenai/dr-tulu2
# Date: 2026-12-01
# Source: Hugging Face Blog (Ai2)

**Author:** Kyle Wiggers (Ai2Comms), published by allenai

## Summary

Ai2 released DR Tulu 2, an open deep research agent, and DR-Anything, a framework that automatically builds simulated search environments for training such agents. The 4B-parameter model, DR-Tulu2-4B, is trained with reinforcement learning and no distillation. The authors say it sets a new state of the art among open deep research agents on 9 of 10 benchmarks.

## Key points

- Training agents on live web search is costly and slow. DR-Anything instead builds a local search environment from a document collection and a few seed questions.
- Simulated training cost $17.52 in search fees, compared with $4,548 on the live web; agent trained in simulation performed as well on the live web as agents trained there directly.
- The model was trained across three environments (General Web, Science, and Finance), and each stage improved average benchmark performance.
- The model, training data, code, and a technical report are available on Hugging Face and GitHub.
