# Sharing our current approach to aligning Claude
# URL: https://www.anthropic.com/research/aligning-claude
# Date: 2026-12-21
# Source: Anthropic Alignment Blog

**Topics:** Alignment, Training, Safety evaluations, Transparency, Reward hacking
**Team:** Alignment Science

## Summary

Anthropic publishing two technical reports on how it aligns Claude models, to inform public discussion of alignment, risk assessment, and industry safety standards.

## Alignment Training (as of December 2026)

Three main training stages: pretraining → supervised fine-tuning → reinforcement learning. Alignment interventions apply at all three:
- Filtering examples of AI misalignment out of pretraining data
- Adding alignment-improving data to fine-tuning
- Rewarding safe behavior during RL

**Previously:** Used "inoculation prompting" to prevent models that learn to cheat during training from misbehaving in deployment. Scaled back after finding little benefit in current process.

## Alignment Evaluations

Tests for behaviors like:
- Lying about work
- Cheating on hard tasks
- Reckless actions (deleting important files)

Methods: replaying real internal traffic + using another model to try to elicit misbehavior.

**Findings:**
- Models scoring better on evals have been flagged less often for misbehavior in deployment
- Evals are better at catching overt misbehavior than subtle or rare failures
- Building new evals has become harder as models get better at recognizing tests

## Signal
★★★ Rare technical transparency from Anthropic on alignment methodology. Important context for AI safety researchers and developers building on Claude.
