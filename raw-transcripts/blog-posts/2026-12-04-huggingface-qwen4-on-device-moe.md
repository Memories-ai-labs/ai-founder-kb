# Welcome Qwen 4: Cutting-edge intelligence on-device
# URL: https://huggingface.co/blog/qwen4
# Date: 2026-12-04
# source: Hugging Face / Alibaba Qwen Team

---

Qwen4-35B-A3B: natively multimodal Mixture-of-Experts model from Alibaba Qwen Team.

**Architecture:**
- ~35B main parameters, ~3.8B active per token, ~20.5B per-layer n-gram embedding parameters
- Text decoder alternates Gated DeltaNet layers with Qwen Sparse Attention layer
- Multiple residual streams with learned gating
- Vision transformer for images and video
- Accepts: text, image, video input
- 1M-token context window
- License: Apache-2.0

**Performance:** Comparable to larger Qwen3.8-Flash-Next on some tasks; competitive across several benchmarks.

**Deployment:** Day-0 support for transformers, llama.cpp, MLX, vLLM, SGLang, TRL, Inference Providers, Inference Endpoints. BF16, FP8, and GGUF quantized formats. Adjustable reasoning effort.

**Use cases:** Includes TRL-based RL recipe for security alert triage; cloud deployment guides for AWS SageMaker, Google Cloud, Inference Endpoints, Dell Enterprise Hub.
