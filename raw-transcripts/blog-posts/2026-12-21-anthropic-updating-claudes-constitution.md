# Updating Claude's constitution
# URL: https://www.anthropic.com/news/updating-claudes-constitution
# Date: 2026-12-21
# Source: Anthropic (Research/Policy)

## Summary

Anthropic published version 2 of Claude's constitutionification. Broadly similar in approach to the January 2026 version, but significantly shorter with key structural changes.

## Key changes from v1

- **Shorter overall** — refined and condensed throughout
- **Multi-agent guidance** — adds explicit rules for Claude operating as an agent collaborating with other AI agents (including other copies of Claude)
- **Restructured framework** — now organized around Claude's "role" and "character" rather than four ranked values, though broad safety remains top priority
- **Terminology:** Removes "corrigibility"; replaces two earlier heuristics with an "exemplary professional test"
- **New section:** "Context on Anthropic's views" added
- **Tightened constraints:** Bars unauthorized whistleblowing; specifies that if the principal hierarchy is compromised, Claude should become "safely passive"
- **Feedback:** Over 100 outside contributors provided input; Anthropic invites further feedback

## Significance for AI developers

The move to explicit multi-agent coordination rules is the most practically significant change — it directly addresses how Claude should behave when acting within agent networks, taking instructions from other AI models, and deciding when to defer vs. refuse. This is a live engineering problem for teams building agentic systems on Claude.
