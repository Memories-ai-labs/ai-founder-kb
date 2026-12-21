# Mistral 5. Nano and Flash ("NemoChonks")
# URL: https://mistral.ai/news/mistral-5/
# Date: 2026-12-17
# Source: Mistral AI Blog

Mistral announces two open-weight preview models developed with NVIDIA: Mistral 5 Nano and Mistral 5 Flash.

**Mistral 5 Nano:**
- 95B parameters, 7B active (MoE)
- Runs on a single NVIDIA Hopper GPU
- Pricing: $0.105/M input, $0.0125/M cached input, $0.30/M output tokens

**Mistral 5 Flash:**
- 422B parameters, 24B active (MoE)
- Matches recent models from DeepSeek, GLM, and Qwen at a smaller active-parameter size
- Scores 40.4 on Artificial Analysis Intelligence Index
- In Mistral's own monorepo test on 200 merged PRs: Flash solved 77% of tasks (up from 60% for Mistral Large 4)
- Pricing: $0.21/M input, $0.025/M cached input, $0.60/M output tokens

**Positioning:**
- Both models designed for defensive cybersecurity work that runs on company's own infrastructure
- Refuse malicious cyber requests more often than other open-weight frontier models (Mistral's claim)
- Offensive security access limited to vetted partners through a KYC-based program

**License:** Mistral Ecosystem Open-Weight 5 (modified MIT). Free for most uses; restrictions for model hosters and large companies earning significant revenue from the models.

**Availability:** Weights on Hugging Face; on OpenRouter and Mistral's platform; accessible to paid users via Mistral Vibe.
