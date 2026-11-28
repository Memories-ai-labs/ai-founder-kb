# Supercharging transformer residual connections (DeepCrossAttention)
# URL: https://research.google/blog/supercharging-transformer-residual-connections/
# Date: 2026-11-23
# Source: Google Research Blog

**Authors:** Kyriakos Axiotis (Staff Research Scientist), Thomas Fu (Principal Engineer), and collaborators Mike Heddes, Adel Javanmard, MohammadHossein Bateni, Vahab Mirrokni — Google Research

**Paper:** "DeepCrossAttention: Supercharging Transformer Residual Connections" (ICML 2025, arXiv:2502.06785)

## Problem

Standard transformer residual connections add a layer's output to its input with equal weight for every earlier representation. In deep networks, this causes "information dilution": fine-grained features from early layers get averaged or distorted as they propagate, so the network often has to recompute them, reducing learning efficiency.

## Proposed Method: DeepCrossAttention (DCA)

DCA generalizes residual connections so each layer can select and route features from the full history of preceding layers, rather than receiving a fixed additive sum. Two mechanisms:

1. **Dynamic layer routing:** For each token, DCA computes unique mixing weights — a static learnable base plus an input-dependent projection. Network can shift per token from purely sequential to fully parallel processing.
2. **Depth-wise cross-attention with split Q/K/V:** Standard attention operates across tokens; DCA applies attention across layers. Each token queries a dynamically weighted mixture of all prior layer embeddings.

## Experimental Results

- **Training efficiency:** DCA matched standard transformer performance in up to 5× fewer training steps
- **Depth reduction:** Reached lower perplexity with 30 layers vs. 42 needed for standard transformer (29% depth and parameter reduction)
- **Parameter overhead:** Less than 0.2% additional parameters
- **Retrofitting:** DCA can be initialized to behave like a standard residual network, so it can be added to a pretrained transformer and briefly trained — reduced LM1B perplexity by 0.19 vs. 0.02 for continued standard training
- **Benchmarks:** Evaluated on C4 and LM1B language modeling plus synthetic and image classification tasks

## Significance

Reduces required parameters by 30–40% while achieving comparable or better quality. The technique also applies to existing pretrained models without retraining from scratch.

## Related Work

- **Attention Residuals (Moonshot AI):** Learnable softmax attention over prior layers using layer-specific pseudo-queries
- **Hyper-connections:** Widen residual stream into parallel channels; can destabilize training at scale
- **Manifold-constrained hyper-connections:** Doubly stochastic mixing matrices via Sinkhorn-Knopp for stable signal propagation
