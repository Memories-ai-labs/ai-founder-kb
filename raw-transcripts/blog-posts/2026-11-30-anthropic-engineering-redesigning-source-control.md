# Redesigning source control at Anthropic
# https://www.anthropic.com/research/redesigning-source-control
# 2026-11-30
# Anthropic Engineering Blog

Redesigning source control at Anthropic

In May 2026, Anthropic averaged around 2,500 code changes merged per day; as of September, we merged over 30,000 per day. We don't expect this rate of growth to slow down anytime soon; the latent demand for merging code is practically infinite, and every bottleneck we remove immediately leads to a further increase in the amount of code we produce.

In order to support this growth, we built Scion, an in-house version control system, and fully migrated our monorepo from git in five months. We also built and shipped a code review surface (called Antique), code search, a rich source control IAM system, novel ways of managing and landing large amounts of reviewed code, and more, all in that same time period.

Claude's ability to write code was both what put us in this situation in the first place and how we were able to quickly build a high-quality, scalable system to deal with it.

**The git scaling problem**

Git is a decentralized system: every clone is a complete, self-contained repository that can compute diffs, read history and blame, and check out any revision while fully offline. As our monorepo grows, it increasingly doesn't fit that design space. The history of our main branch alone is almost 100 GB, and a compressed working copy is over 25 GB. We perform on the order of 25 million code checkouts per day for CI, before counting developer environments, agent sandboxes, and research jobs. Fetched naively, that would be over 600 PB of git traffic per day.

Git offers tools for working with a slice of a repository, such as shallow clones, sparse checkouts, and promisor remotes. We've used all of them — at our peak, we operated several hundred internal git mirrors to deal with the load. This bought us time, but they became harder to operate as our merge rate increased.

**Principles for agent-scale source control**

Taking a step back, we noticed that like most companies we were using git as a centralized system with one authoritative copy, but nearly all of our clients were agents and jobs that are online by definition. The properties that make git excellent for distributed, offline work were actively undermining our ability to scale.

So we asked: if we designed source control with the fact that agents are always online in mind from the start, what would it look like?

**What we built: Scion**

Scion is an in-house version control system designed for agent-scale coding:

- Centralized architecture (since all our clients are online)
- Lazy materialization: files are fetched on demand rather than cloned wholesale
- Efficient diff and blame over partial history
- Native support for concurrent agent sandboxes
- Tight integration with our CI and code review (Antique) tooling

The migration from git to Scion was completed in five months — itself an example of what Claude enables at scale.

**Key signal for founders**

This post is a window into what happens when AI coding reaches production scale inside a lab. The bottleneck is no longer writing code — it's developer infrastructure built for human velocity. Organizations building seriously with agentic coding will likely hit these same limits within 2–3 years.
