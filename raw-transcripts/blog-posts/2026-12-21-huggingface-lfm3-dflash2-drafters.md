# Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters
# URL: https://huggingface.co/blog/LiquidAI/lfm3-dflash2
# Date: 2026-12-21
# Source: Hugging Face / Liquid AI (Engineering)

## Summary

Liquid AI releases two speculative-decoding draft models for on-device inference of their LFM3 models: LFM3-1.7B-DFlash2 and LFM3-VL-2B-DFlash2.

## Performance results

- **Apple M5 Max:** LFM3-1.7B generates 1,353 tokens/sec (~3.4× faster than 400 t/s baseline without drafter)
- **Samsung Galaxy S26 Ultra:** LFM3-1.7B generates 178 tokens/sec (~4.5× faster than 40 t/s baseline)
- For less compute (Apple M4), Liquid AI offers DSpark drafters

## Technical approach

- Draft tree (not single candidate path): builds tree of most likely candidates, adapts shape to drafter confidence
- Each drafter: 338.8M parameters, drafts 15 tokens per pass
- Trained on BF16 model rollouts, deployed against 4-bit quantized targets
- With sampling: modified rejection scheme keeps output distribution identical to target model
- Tree sizes tuned per chip: 15 on M5 Max, 34 on Galaxy S26 Ultra

## Availability

- Runs on Apple silicon with Metal 4 Neural Accelerators (M5, A19, newer)
- Model weights and reference engine (`lfm3-metal`) open on HuggingFace

## Significance for AI builders

On-device inference at 4.5× speedup via speculative decoding is a meaningful step toward viable private/offline AI. The approach (draft trees + chip-specific tuning) is transferable to other model families. Combined with LFM3's existing efficiency profile, this positions Liquid AI as a serious competitor for edge/on-device deployment.
