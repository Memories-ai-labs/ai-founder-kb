# tokenizers v1.0.0: Faster. Correct. Everywhere.
# URL: https://huggingface.co/blog/tokenizers-v1-release
# Date: 2026-12-16
# Source: Hugging Face (Engineering)

## Summary

Hugging Face releases tokenizers v1.0.0 — a major rewrite achieving up to 50× faster tokenization vs. v0.23, with smaller memory footprint and new WebAssembly bindings.

## Performance highlights

- **Speed:** Up to 50× faster single-thread encode throughput vs. v0.23
- **Parity:** Same token IDs as v0.23.3 in 99.99% of encodes across the 50K most-downloaded Hub models
- **Footprint:** Native library 2.1× smaller on Linux/macOS; Llama 3 tokenizer goes from 27.1 MiB → 9.8 MiB (Rust API)
- **WebAssembly:** New WASM bindings under 2 MB unpacked, alongside Python, Node.js, Rust

## Technical optimizations

1. `bitcannon` — SIMD pre-tokenizer replacing regex engine (removes Oniguruma and Unicode runtime dependencies)
2. Perfect-hash (PtrHash) vocabulary tables — compact, one comparison per lookup
3. SIMD scan for added tokens, grouped by first byte
4. Caching and "fold" tables skipping BPE merges for common tokens
5. 512×512 lookup grid for frequent symbols + two merge engines chosen by word length
6. Reusable scratch buffers removing heap allocations on encode path
7. Multi-threading splitting batches at safe boundaries

## Limitations

- No training API yet
- Some v0.23 features (windowing, token byte offsets) not yet ported
- 🤗 transformers still uses v0.23

## Significance

For AI engineers building at high throughput, 50× tokenization speedup meaningfully reduces latency and cost in preprocessing pipelines. The WASM bindings open client-side and edge tokenization use cases previously requiring server round-trips.
