# The Open Data Behind Nemotron Models
# URL: https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models
# Date: 2026-12-10
# Source: Hugging Face Blog (NVIDIA)
# Authors: Will Jennings, Michael Boone, Timo Roman, Reka Kovacs, Jane Polak Scowcroft, Vikranth Jeyakumar, Apoorv Chaudhary (NVIDIA)

## Openness

Nemotron 3 Nano, 3 Super, 3 Ultra, and 3.5 Super VL each scored 83/100 on the Artificial Analysis Openness Index. Mozilla review identified Nemotron as the only model family in its survey making any training data available.

## Pretraining Data

- Nemotron 3 Nano and 3 Super: ~25 trillion tokens
- Nemotron 3 Ultra: ~20 trillion tokens
- Released corpora: Nemotron-CC, Nemotron-Pretraining-Code, Nemotron-CC-Math (some synthetic)

## Post-Training Data

NVIDIA released SFT datasets covering: chat, math, code, tool use, safety, multilingual use.

For reinforcement learning: published training blends built on NeMo Gym. Seven public 3 Ultra blends hold ~338,000 prompts.

## Synthetic Data Generation

Models used: DeepSeek, GLM, gpt-oss, Kimi, Mistral, phi-4, Qwen, Nemotron. Generated data passes structural checks, automated verification, and targeted filters. Dataset cards name the generating model for each chat dataset.

## Scope

72 Hugging Face datasets used in training are public across the seven Nemotron 3 and 3.5 models. Released datasets are a subset of what was used in training.

## Significance

Represents a push toward transparency in model training data. At the time of publication, Mozilla identified Nemotron as uniquely willing to release training data among frontier models surveyed.
