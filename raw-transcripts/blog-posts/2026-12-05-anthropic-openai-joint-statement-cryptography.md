# Joint statement from Anthropic and OpenAI on recent advances in cryptography
# URL: https://www.anthropic.com/news/joint-statement-cryptography
# Date: 2026-12-05
# Source: Anthropic

Also published by OpenAI at: https://openai.com/index/joint-statement-recent-advances-cryptography/
Category: Announcements | Topics: Cybersecurity, Safety evaluations, National security, Partnerships

---

## Summary

Researchers at Anthropic and OpenAI separately discovered weaknesses in some internet cryptography while testing unreleased AI models. The joint statement was coordinated with the US government.

## Key Points

**Nature of the finding:**
- Weaknesses discovered in underlying mathematical foundations of some internet cryptography
- As stated: "The weaknesses are in the underlying mathematics and have always existed"
- The weaknesses are not an immediate public threat
- Not related to NIST's post-quantum cryptographic standards (those are unaffected)
- Unrelated to Anthropic's recent papers on lattice cryptography

**How found:**
- Discovered independently at both labs while testing unreleased AI models
- Suggests AI-assisted cryptanalysis may be accelerating classical attacks

**Government coordination:**
- Both companies reported findings to the US government
- Coordinating on disclosure timing with government agencies
- Supporting government's call to migrate to post-quantum cryptography

**Company actions:**
- Accelerating own migrations to post-quantum cryptography
- Critical systems finishing migration earlier
- Rest of infrastructure completing migration by H1 2027
- Restricting access to the specific findings internally
- Not publishing methods or exact discovery timelines
- Adding safeguards to prevent their models from helping develop attacks on widely used cryptography

## Context

This statement came the same week as a broader industry push for post-quantum migration:
- Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle jointly endorsed NIST post-quantum guidance
- Cloudflare moved its migration timeline from 2029 to 2027
- FT reported the findings suggest AI could attack some cryptographic schemes sooner than previously expected

## Significance for AI Founders

This is an early example of AI labs voluntarily disclosing AI-discovered security vulnerabilities to governments rather than publishing them directly. It signals:
1. AI is now being used for active cryptanalysis, not just crypto research
2. Responsible disclosure frameworks are being applied to AI-discovered vulnerabilities
3. Cross-lab coordination on security matters is becoming normalized
