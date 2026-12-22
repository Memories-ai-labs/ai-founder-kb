# SmolSwarm: learning to collaborate through self-distillation
# URL: https://huggingface.co/blog/smolswarm
# Date: 2026-12-17
# Source: Hugging Face (Research)

## Authors
Loubna Ben Allal, Lewis Tunstall, Edward Beeching, Carlos Miguel Patiño, Amine Dirhoussi, and Leandro von Werra

## Summary

SmolSwarm is a training recipe that teaches language model agents to collaborate through a shared message board. The team fine-tuned Qwen3.5-9B on its own successful collaborative trajectories (self-distillation), and tested it in swarms of up to 16 agents on two math benchmarks (AoPS Bench and similar).

## Key findings

- **Efficiency:** A 4-agent team of the tuned model matched a 16-agent team of the base model while using ~4.8× fewer output tokens on AoPS Bench
- **Generalization:** Training on 4-agent teams still improved performance at 16-agent scale — gap on hardest problems widened to 11.2 percentage points at 16 agents
- **vs. alternatives:** Collaboration beat token-matched serial reasoning and majority voting on both accuracy and latency
- **Training insight:** Training on individual solutions improved solo accuracy but *hurt* team performance. Training on collaborative trajectories improved both
- Early RL-on-teams results included, described as preliminary

## Releases

- Model weights on HuggingFace Hub
- Training and evaluation code (open source)
- Pi Swarm: terminal tool for running agent swarms
- Datasets for collaborative trajectories

## Significance for AI builders

SmolSwarm demonstrates that multi-agent collaboration can be *trained* directly into models rather than engineered purely at the system level. The finding that "solo training hurts team performance" is a practical warning for anyone fine-tuning models for agentic deployment without team-aware training data.
