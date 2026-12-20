# Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters
# URL: https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts
# Date: 2026-12-18
# Source: Hugging Face Blog (NVIDIA)

Author: Meshari Alaeena (malaeena), NVIDIA

## Key Findings

- Writing the transcription instruction in Arabic instead of English lowered word error rate (WER) on the 6,189-clip SADA test set from 56.55% to 45.27%
- Many English-prompt outputs appeared in wrong scripts (e.g. Tamil) even when instructing for Arabic script
- Pattern held across six test sets (Open Universal Arabic ASR Leaderboard)
- Naming Arabic inside an English prompt did NOT recover the gain
- Restricting output to Arabic characters at decoding time made accuracy worse

## Recommendation

Start with an Arabic instruction placed in the user message before the audio, then score English and Arabic prompts on a representative sample before choosing.

## Context

SADA test set weighted toward Najdi, Khaliji, and Hijazi speech. Casablanca had highest WER at 63.32% under Arabic instruction.
