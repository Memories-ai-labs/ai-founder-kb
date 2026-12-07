# Introducing Transcribe 2 — the new frontier for open-weight speech recognition
# URL: https://cohere.com/blog/transcribe-2
# Date: 2026-12-07
# Source: Cohere

Author: Cohere Team
Category: Product Launch | Topics: Speech recognition, Open weights, ASR, Multilingual

---

## Overview

Cohere releases **Transcribe 2** (2B parameters) and **Transcribe 2 Nano** (450M parameters), both Apache 2.0 licensed with weights on Hugging Face. Claims best-in-class word error rate among open-weight models.

## Models

| Model | Parameters | WER (English avg) | WER (European multilingual) |
|-------|-----------|-------------------|---------------------------|
| Transcribe 2 | 2B | 4.39% (7 datasets) | 2.55% (6 languages) |
| Transcribe 2 Nano | 450M | Matches original Transcribe | — |

Cohere claims Nano beats ElevenLabs Scribe v3 and Mistral Voxtral Mini Transcribe 3 on English.

## Performance Highlights

- **Throughput**: Transcribe 2 at >8,700× real time (batch); Nano at >20,000×
- **Online serving** (vLLM, single H100): 4,310× (Transcribe 2), 8,120× (Nano)
- Strong on: noisy/far-field audio, long-form recordings, accented English, code-switching

## Features

- Word-level timestamps
- Automatic language detection
- Verbatim or clean transcript modes
- 14 languages: English, major European, Mandarin, Japanese, Korean, Vietnamese, Arabic

## Availability

- Open weights on Hugging Face (Apache 2.0)
- Cohere API
- Model Vault (managed inference)
- North and Compass users

## Context

Part of Cohere's enterprise-focused open-weight strategy. Competing with ElevenLabs (Scribe), Mistral (Voxtral), and OpenAI (Whisper) in ASR. Positioning around throughput efficiency for enterprise batch workloads.

[NOTE] Performance figures are Cohere's self-reported benchmark results, not independently verified.
