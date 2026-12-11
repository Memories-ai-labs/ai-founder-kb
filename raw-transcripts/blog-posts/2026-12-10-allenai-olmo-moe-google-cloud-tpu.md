# Training the next Olmo with Google Cloud TPUs
# URL: https://huggingface.co/blog/allenai/google-cloud-neurips
# Date: 2026-12-10
# Source: Hugging Face Blog (AI2 / AllenAI)
# Author: Kyle Wiggers (Ai2Comms)

## Summary

Ai2 and Google Cloud pretrained the next Olmo — a mixture-of-experts (MoE) model with 72.6B total parameters (4.1B active per token) — on 14 trillion tokens using 3,072 TPU v4 chips over 17.8 days.

## Key Findings

- Early tests: matches or beats Olmo 3 32B while using ~70% less training compute
- Architecture uses mixture-of-experts with expert-routing changes
- Target release: early 2027

## Significance

Demonstrates open-weight frontier models competing with closed models on training efficiency. AllenAI continuing to push open-source AI training at scale in collaboration with cloud providers.
