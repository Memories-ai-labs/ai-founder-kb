# Post-quantum SSH on the Hub
# URL: https://huggingface.co/blog/ssh-post-quantum
# Date: 2026-12-08
# Source: Hugging Face Blog
# Author: Adrien (XciD)

## Summary

Hugging Face announces SSH host key rotation on December 9, 2026 at 09:00 UTC for `hf.co`, `ssh.hf.space`, and `ssh.hf.jobs`, adding post-quantum host keys. The move responds to Anthropic and OpenAI's Dec 5 joint statement on cryptographic weaknesses.

## Key Changes

- Host keys will change; servers stop accepting RSA signatures using SHA-1 (RSA still works with SHA-2)
- Servers will offer hybrid key exchange `mlkem768x25519-sha256`
- Users can add `ssh-mldsa44-ed25519` keys in SSH key settings
- DSA keys no longer accepted

## User Actions Required

**Personal machines:** After rotation, SSH will warn about host identification change. Use `ssh-keygen -R` to remove old entries, add new `known_hosts` lines, connect with `StrictHostKeyChecking=yes`.

**CI and automation:** Add new `known_hosts` lines before the rotation, then remove old ones afterward.

**DSA users:** Switch to an Ed25519 key.

## Why

Citing "store now, decrypt later" risk and December 5 joint statement from Anthropic and OpenAI about weaknesses in some current cryptography. Hybrid key exchange keeps connections secure as long as either component holds.
