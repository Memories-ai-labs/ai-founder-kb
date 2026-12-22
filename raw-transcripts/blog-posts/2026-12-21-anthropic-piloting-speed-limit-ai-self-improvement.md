# Piloting a speed limit on AI self-improvement
# URL: https://www.anthropic.com/news/piloting-a-speed-limit
# Date: 2026-12-21
# Source: Anthropic (Policy)

## Summary

Anthropic describes a pilot program introducing a 14-day waiting period after training a new frontier model, during which the model can be used for safety work but not capabilities research. This is a first-of-its-kind voluntary "speed limit" on AI self-improvement.

## Key details

**Background:** Announced November 30. The goal is to keep humans "in the loop as AI takes on more of its own development."

**The model:** "Model 8" finished training December 3. It was substantially better at writing kernels and slightly better at ML research — triggering the waiting period.

**What was restricted during the 14-day window:**
- Compute multiplier research
- Work to speed up training
- Building environments and data for capabilities
- Directing other models to do this work

**What was allowed:** Math and science, security fixes, product building, reviewing code, with gray areas handled case-by-case.

**Enforcement mechanism:**
- Staff attestation to follow the policy
- Small adjudication team for unclear cases
- AI agents searching for violations
- Policy revised iteratively

**Results:** Capabilities work estimated at ~0.3% of Model 8's usage vs. ~12% for the previous model in its first 14 days — a ~98% reduction. Most violations found were minor and unintentional.

**Open problems:**
- Math/science results could indirectly feed capabilities (rule eventually lifted)
- Considering location-based rules for research compartments
- Red-teaming the policy
- Improving evals for deciding which models need a waiting period

**Significance:** Anthropic calls this a proof of concept that could inform future legislation, and published a redacted version of its internal policy.

## Context
This announcement came alongside the release of Claude Opus 5.6 and Sonnet 5.6 and the updated Claude constitution — Anthropic's most significant policy day since the August 2026 Risk Report. The speed limit pilot was a direct response to the AI self-improvement threshold being crossed with Model 8.
