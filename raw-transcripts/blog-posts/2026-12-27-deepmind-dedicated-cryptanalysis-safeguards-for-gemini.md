# Dedicated cryptanalysis safeguards for Gemini
# URL: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
# Date: 2026-12-27
# Source: Google DeepMind

[NOTE] Summary archived; full text at source URL.

## Summary

Google DeepMind added safeguards to its Gemini models (Carbon, Neon) to prevent use in breaking widely used cryptographic schemes.

**Context:**
- Recent AI-assisted cryptanalysis progress suggests some common schemes are weaker than previously believed
- December 2 advisory from NSA, CISA, and the Office of the National Cyber Director urged faster migration to post-quantum encryption
- Google joined seven other AI labs and internet companies pledging support for the transition

**Policy changes:**
- Updated Generative AI Prohibited Use Policy to explicitly ban using Gemini to reduce security of widely used cryptography
- Restrictions target weakening cryptographic hardness assumptions or reducing computational complexity gaps affecting cryptography

**Allowed uses remain:**
- Porting code to post-quantum cryptography
- Using cryptographic libraries
- Security reviews and defensive operations
- Education, academic work (cryptography textbooks, formal proofs, e.g., verifying Signal protocol with AlphaProof Code)

**Limitations acknowledged:**
- AI-based guardrails may sometimes refuse legitimate requests; Google is working to reduce false positives
- Fairwind Program provides a pathway for cyberdefenders needing access

## Key signals for founders

- Cryptography guardrails becoming an industry-wide trend (following similar Anthropic restrictions flagged by developers this week)
- Post-quantum cryptography migration now has explicit AI lab support — business opportunity for infra/tooling startups
- The dual-use tension (defensive vs. offensive) is shaping how AI labs set policy; founders building security tooling must anticipate evolving guardrails
