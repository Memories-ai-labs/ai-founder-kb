# Updating the alignment and AI R&D risk assessments from our August Risk Report
# URL: https://www.anthropic.com/news/risk-report-updates
# Date: 2026-12-10
# Source: Anthropic News
# Topics: Responsible Scaling Policy, Alignment, Cybersecurity, Transparency, Reward hacking

Anthropic published two updates to its August 2026 Risk Report, based on how its newest internal models have changed its view of catastrophic risk.

## Alignment Risk

- **Previous rating:** "very low" (August 2026)
- **New rating:** "low" (higher than before)
- **Why:** Current best model ("Model 7") is substantially more capable than August models, making confidence in the assessment harder to maintain. Assessment partly rests on subjective judgment. Not based on any internal incident or specific alignment-related observation.

## Automated AI R&D Risk

- **Previous rating:** "low" (August 2026)
- **New rating:** "uncertain" — can no longer confidently call it low, but "medium" or "high" would overstate it
- **Key reasons:**
  - No frontier developer currently has security strong enough to stop the most sophisticated, well-resourced threat actors from stealing model weights
  - Full automation of AI R&D has not occurred, BUT models have begun producing improvements good enough for direct production use
  - Without deliberate pacing, AI development could accelerate further

## Mitigations Taken

**Development pacing:**
- Pretraining for next frontier model delayed until January; further delay possible
- Testing 14-day waiting period before using new frontier models for capabilities research

**Safety and security:**
- Risk assessments before training and internal deployment (expanding to pretraining and external deployment)
- Highly restricted computing clusters required for most capable models
- Cleanup of flawed RL environments and pretraining data (can reward cheating → broader misalignment)

## Why Publish

Transparency about risks it poses, helping public understand where AI developers should focus. Encourages other frontier labs to report on their risks. Next full Risk Report coming in coming months.
