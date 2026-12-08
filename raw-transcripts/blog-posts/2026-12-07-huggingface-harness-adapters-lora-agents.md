# Harness Adapters for All, Now!
# URL: https://huggingface.co/blog/harness-adapters-for-all
# Date: 2026-12-07
# Source: Hugging Face Blog
# Authors: ben burtenshaw, Younes B, Nathan Habib, Lysandre

## Summary

Hugging Face introduces harness adapters: small LoRA weight sets added to open-weight models to specialize them for a specific agent harness (Pi, Hermes Agent, Codex CLI, etc.) while keeping base weights frozen.

## How Training Works

1. Harness runs tasks in a sandbox
2. Proxy records generated tokens
3. Verifier grades results
4. TRL's asynchronous GRPO trainer updates the LoRA
5. Reward favors successful attempts using fewer tool calls

## Results

- Six Inkling 2 Mini adapters were trained
- On Terminal-Bench 2.1: Pi adapter solved 70.8% of tasks (vs 56.2% base model) in at least one of three attempts, under one-hour limit
- Main benefit: efficiency — fewer output tokens and tool calls
- Qwen4-35B-A3B: At higher reasoning effort, some adapters cut output tokens by 35–59%

## Key Insights

**Task selection:** Useful training tasks are those where attempts sometimes succeed and sometimes fail. Authors built UltraTerminal dataset (~5k tasks) and scored difficulty with reference models.

**GRPO troubleshooting signals:**
- Harness errors
- Number of groups per step
- Truncation rates
- Zero-advantage groups
- Environment bugs
- Safety monitoring with `safeagents`

**UltraCyber:** Defensive code-repair experiment — averaging LoRA checkpoints improved Patch-Eval resolve rates.

## Getting Started

Training an adapter for LFM3-1.7B in Pi costs ~$10 on Hugging Face Jobs. Use `harness-adapter` tag on model cards.
