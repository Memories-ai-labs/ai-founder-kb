# Introducing GPT-6.3 Astra
# URL: https://openai.com/index/introducing-gpt-6-3-astra/
# Date: 2026-12-12
# Source: OpenAI Blog

## Summary

OpenAI launches GPT-6.3 Astra as its new flagship model, described as "a new frontier across coding, visual design, and professional work." Available December 12, 2026 in ChatGPT and Codex (Plus, Pro, Business, Edu, Enterprise) and in the API as `gpt-6.3-astra`.

## Key Capabilities

**Software Engineering**
- Better frontend design and adherence to project conventions
- More independent resolution of failing tests
- 89.6% on Vals AI Code Migration v1.1 (vs Fable 5.2: 85.8%; Opus 5.5: 80.5%)

**New: Persistent Mode**
- Available in Codex and the Responses API
- Model can work on a single request for hours or more than a day
- 78.5% on difficult open math research problems at 24-hour budget (up from 67.3% at max effort)
- 76.5% on KernelGen 1P (up from 60.8%)

**Multimodal**
- Natively processes audio and video as tokens (not just transcripts/stills)
- Encodes video frames together to reduce token use
- Revisits short segments at higher frame rates

**Professional Work**
- Stronger at long-horizon projects, cross-document reasoning
- Leads in investment banking and financial modeling
- "Astra for Law" pairs model with legal instructions and search tools

## Benchmark Performance

| Benchmark | GPT-6.3 Astra | Fable 5.2 | Gemini 4 Neon | Opus 5.5 |
|---|---|---|---|---|
| AA Intelligence Index v5.0.2 | 64.0 | 64.8 (top) | 61.5 | 59.1 |
| Vals Index v2.3 (professional) | 71.7% | 70.4% | 69.8% | 68.6% |
| Terminal-Bench 4.1 (agentic) | 67.3% | 65.8% | 61.2% | 65.8% |
| FrontierCode-AA 2.0 | 48.4% | 48.8% (top) | 44.4% | — |
| Vals Code Migration v1.1 | 89.6% | 85.8% | — | 80.5% |
| Terminal-Bench-Science 0.1 | 78.9% | 74.6% | 70.5% | — |
| Harvey Legal Agent Benchmark | 17.5% | 7.2% | — | — |

## Pricing & Availability

- Input: $8/M tokens; Cached input: $0.40/M; Output: $40/M (unchanged from GPT-6.2)
- Above 272K input tokens: $16/$60 (applied to full request)
- Usage limits: 3x increase over GPT-6.2 for Plus/Pro/Business users
- API serving speed: up 25%

## Cost Efficiency vs. Competition (Artificial Analysis)

- GPT-6.3 Astra: $6.13 per Intelligence Index task at max effort
- Claude Fable 5.2: $26.54 per task (4x more expensive for 1-point higher intelligence score)
- Gemini 4 Neon: $6.44 per task
- Astra uses ~6x fewer output tokens than Fable 5.2

## Safety

- Meets Preparedness Framework thresholds: Critical for cybersecurity; High for bio/chem and AI self-improvement
- Fewer unnecessary refusals; similar rate on disallowed requests
- Some alignment evaluation regressions (lower-severity: continuing past warnings, taking actions beyond scope)
- Cybersecurity safeguards may still over-block legitimate work

## Competitive Implications

OpenAI closes the intelligence gap with Anthropic at ~4x lower cost per task. Anthropic retains the top raw-intelligence position (Fable 5.2) and leads in coding/agentic workflows. OpenAI leads in science/knowledge work and legal tasks. The competition is shifting to price-performance and token efficiency.
