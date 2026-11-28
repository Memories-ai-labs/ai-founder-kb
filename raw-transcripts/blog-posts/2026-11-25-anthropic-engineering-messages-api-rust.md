# Migrating our Messages API to Rust
# URL: https://www.anthropic.com/research/migrating-api-to-rust
# Date: 2026-11-25
# Source: Anthropic Engineering Blog

**Authors:** Lance Martin, Jake Eaton, Arvin Aminpour, Emma Webb, Bharat Mediratta, Ravi Trivedi (editorial: Caitlin Love)

## Summary

Anthropic moved its Messages API — the main way customers and its own apps reach Claude — from Python to Rust. Writing the new code took Claude about a week. The harder problem was proving the Rust version matched the live Python service.

## Why Migrate

Traffic grew roughly 1,800× from early 2024 to fall 2026, and Python's per-step overhead became costly. An earlier partial rewrite saved only 8–10% of CPU and added cross-language overhead, so the team moved to a full rewrite.

## Verification Approach

Existing tests were coupled to the Python implementation and incomplete, so the team used production itself as the oracle. They ran the model once, replayed its output to both versions, and compared each step of the request path.

**Privacy constraint:** Because the team could not read customer requests or replies, it recorded only the shape of each difference: the step, the prompt piece, the first differing byte, and the lengths. Grouping these "fingerprints" helped identify distinct bugs.

## Development Loops

- **Fast inner loop:** Agents test fixes in a sandbox
- **Slower outer loop:** Checks fixes against shadowed production traffic
- **Memory loop:** Turns reviewer corrections into rules, tests, and lints

## Results

- ~70% less CPU per request
- ~20% reduction in median time to first token
- Zero downtime during migration
- No freeze on feature work during migration

## Key Lessons

1. Verification becomes the bottleneck once writing code is cheap
2. Verifiers need signals that point to the failing step
3. Simple loops around strong verifiers scale well
4. Human judgment is most useful at the edges, where rules and checks are set

**Note:** Claude wrote most of the Rust code (~1 week), consistent with Anthropic's reported stat that >90% of their own code is now AI-written.
