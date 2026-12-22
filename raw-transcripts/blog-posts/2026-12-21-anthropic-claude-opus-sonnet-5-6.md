# Introducing Claude Opus 5.6 and Claude Sonnet 5.6
# URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
# Date: 2026-12-21
# Source: Anthropic (Product)

## Summary

Anthropic launches Claude Opus 5.6 and Sonnet 5.6 — major upgrades at the same prices as their predecessors.

## Opus 5.6

- More "conscientious" than Opus 5.5: reads sources more deeply, checks its work
- Gains in: vision, spatial reasoning, front-end web work, chart/document reading, 3D modeling
- Scores 73.0% on Terminal-Bench 4.1
- Safety classifiers added for: biology, cybersecurity, cryptography, narrow AI research (LLM pretraining), harmful images
- Blocked requests redirect to an earlier model; classifiers intentionally strict, will narrow as false positives drop
- Delayed general release to strengthen protections
- Pricing: $4/M input, $20/M output tokens (unchanged)
- Fast mode available on Google Cloud

## Sonnet 5.6

- More "dependable on high-volume work" vs. Sonnet 5.5
- Now the default model on the Free plan
- Pricing: $2/M input, $10/M output tokens (unchanged)

## New features

- Both models rolling out in Claude Duet
- **Claude 3D Builds** — new 3D-model artifact type (debut with Opus 5.6)
- 2× usage limits on eligible paid plans Dec 21 – Jan 3

## Safety testing

- Automated behavioral audit: both models matched or improved on most misalignment measures
- Notable gains in honesty
- Full results in system card

## Early enterprise results

Klarna, Stripe, Unity, GitLab report improvements in debugging, engineering, design, and security tasks.

## Context

Released the same day as the speed limit pilot announcement and updated Claude constitution — Anthropic's most significant product + policy day of Q4 2026. The simultaneous release of safety policy and new model capabilities signals a tighter coupling between capability deployment and safety review going forward.
