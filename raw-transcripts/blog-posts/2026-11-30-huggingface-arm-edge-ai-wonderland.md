# Edge AI in wonderland
# URL: https://huggingface.co/blog/Arm/edge-ai-in-wonderland
# Date: 2026-11-30
# Source: Hugging Face Blog (Arm)

**Author:** Gian Marco Iodice (Arm)

## Summary

A survey of on-device AI capabilities enabled by Arm's ecosystem, covering TTS models, live translation pipelines, and the Arm AI Portal. The central argument: edge AI enables "pervasive intelligence" that works without connectivity — the pen analogy being that good tools disappear into the task.

## Text-to-Speech on Device

**Qwen3-TTS 0.6B Base:** Voice cloning across 10 languages
- Latency: ~240ms on Samsung Galaxy S26, single Arm CPU core with SME2

**Qwen3-TTS 0.6B Custom Voice:** Control over tone and expressiveness

**Phonon-31M (Gradium):** 31M parameter compact TTS
- Latency: ~128ms on Raspberry Pi 5
- Runs 2.5× faster than real-time

## On-Device Live Translation Pipeline

Four-stage architecture, all running locally:

1. **Voice Activity Detection** — Silero VAD (hands-free, no button)
2. **Speech-to-Text** — Parakeet TDT 0.6B (25 European languages, auto language detection)
3. **Translation** — Hy-MT2 1.8B (33 languages, 2-bit quantization, ~600MB footprint)
4. **Text-to-Speech** — Qwen3-TTS or Phonon-31M

Frameworks: LiteRT, ExecuTorch, MNN, llama.cpp; CPU acceleration via Arm KleidiAI.

Application: also powers an e-book reader that reads text aloud and translates passages offline.

## Arm AI Portal

Pre-optimized models for Arm devices across domains:
- **Robotics:** YOLO26n with depth estimation
- **Meeting assistants:** Diarization with Gemma 4 E2B
- **Voice agents:** NeuDecide
- **Image generation:** FLUX.2 Klein 4B
- **Segmentation:** Mobile SAM

## Significance for AI Founders

This post maps the current state of on-device AI capabilities. The key shift: a full translation pipeline (VAD + STT + MT + TTS) now fits on consumer hardware with sub-250ms latency. For founders building in voice AI, multilingual products, or offline-capable applications, edge inference is no longer experimental — it's production-ready on commodity ARM hardware.

The 2-bit quantization of Hy-MT2 (33 languages, 1.8B params, 600MB) is particularly notable as a signal of how aggressive quantization has become for deployment.
