# Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1
# URL: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/
# Date: 2026-12-16
# Source: Google DeepMind Blog

Google introduces two real-time audio and video models built on a prior Gemini 4 Live model foundation.

**Gemini Live 1** (production voice agents):
- Supports 70+ languages, 2,000+ voices
- Improves multilingual task completion and narration during multi-step tool calls
- 88.0% task completion on Sierra's Tau-Bench 3.0 Voice (up from 79.2%)
- Ranks #3 on Artificial Analysis Speech-to-Speech Index

**Gemini Live Duplex 1** (full-duplex model):
- "Can see, listen, and talk at once" — full-duplex architecture
- Can give listening cues, interrupt, and keep watching live video while speaking
- Primarily optimized for English
- Ranks #1 on Artificial Analysis Speech-to-Speech Index
- Both models lead on Hume's Real World VoiceEQ leaderboard

**New benchmark introduced:** LiveAV-Bench (real-time audio-visual conversation)

**Pricing:** Implicit context caching supported on both models with 95% discount on cached input tokens.

**Safety:** Every audio stream carries an imperceptible SynthID watermark; safety evaluations adapted for continuous audio-visual interactions.

**Availability:** Google AI Studio, Live Interactions API; Gemini Live 1 rolling out in Gemini app on mobile.
