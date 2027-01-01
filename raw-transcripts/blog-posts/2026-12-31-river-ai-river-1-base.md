# Introducing River-1-Base: Beyond Frontier Efficiency
# URL: https://river.ai/river-1-base
# Date: 2026-12-31
# Source: River AI Blog

River AI releases River-1-Base: a 2.66-trillion-parameter open-weight foundation model that activates 52.8B parameters per token (50× sparsity) with a native 1M-token context.

## Key Stats

- **2.66T total parameters**, 52.8B active per token (50× sparsity)
- **1,536 experts/layer**, 16 active per token
- **15.42T tokens** of pretraining
- **57.3% MFU** (sustained BF16-eq) on 2,304 GB300 GPUs — double the MFU of prior open MoE runs on Blackwell
- **97.7% goodput** (steady-state 24h median)
- **4 engineers**, ~60 days build time

## Why It Matters

River-1-Base outperforms base and post-trained models built with 2× to 10× more pretraining compute. Trained on 15.42T tokens — half the compute of DeepSeek-V4-Pro-Base, estimated 7×–13× less than Kimi K3.1 Pro.

The model achieves the highest sparsity of any public autoregressive foundation model (50.4×). Dense/moderately sparse models normally need 30+ trillion tokens to reach frontier coding and reasoning quality; River-1-Base achieves it in 15.42T through extreme sparsity.

## Architecture Innovations

- **Hyperball μP**: custom scaling law approach
- **Engram conditional memory**: paired with 1,536-expert routing
- **Rust and CUDA pretraining stack**: enables 57% MFU even at 50× sparsity
- **1M native context**: full context from pretrain, not post-trained extension

## Open-Weight + Mission

Built in the United States. Weights available on Hugging Face. Mission: organizations should fully own the models they use and be able to improve them.

## Benchmarks (Private Eval Set, Dec 2026)

Outperforms River-0-Base significantly on OSS NewFiles coding tasks (Dec 23-29, n=444). Post-training via collaboration available; River API access offered.

## Founder Signal

A team of 4 engineers building a 2.66T parameter model in 60 days at 57% hardware utilization represents a step-change in what a small team can accomplish. HN score: 944 — second-highest AI story of Dec 31, 2026.
