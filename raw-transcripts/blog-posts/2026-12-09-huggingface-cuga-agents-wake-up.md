# Agents That Wake Up: How CUGA Listens, Acts and Reports Back
# URL: https://huggingface.co/blog/ibm-research/cuga-agents-that-wake-up
# Date: 2026-12-09
# Source: Hugging Face Blog (IBM Research)

Category: Agentic AI / Infrastructure

## Summary

IBM Research describes CUGA, an open-source agent harness with proactive trigger capabilities — agents that start work without a user prompt and report results to team chat.

## Key Features

### Event Triggers
- **CRON:** Agent starts on a schedule.
- **PUSH:** Agent starts on external change (e.g., GitHub webhook).
- **POLL:** Agent starts when a periodic check detects something new.

### Channels (Output)
- Agents respond in Discord, Slack, Telegram, WhatsApp within the same thread.
- One agent instance handles multiple chat apps.

## Architecture

- **Runtime events service:** Handles triggers, memory, deduplication, and secrets — does NOT call the model directly.
- **CUGA core agent:** Makes decisions only when triggered by the events service.
- Demo uses gpt-oss-120b on watsonx.ai.
- Clean separation: event processing is stateless relative to model calls.

## Demo: GitHub Watcher

- Monitors CUGA's own repositories.
- Posts daily reports, announces new stars and activity.
- Answers maintainer questions in Discord.
- Read-only on GitHub — never comments, labels, or merges.

## Enterprise Recommendations

- Use an organization-owned GitHub App with read-only access.
- Admin-managed YAML automations (not user-defined).
- Monitor each agent run explicitly.

## Planned Work

- Multi-step, approval-gated proactive agents.
- More complex trigger compositions.

## Takeaway for Founders

Pattern for proactive/background agents: decouple the trigger layer from the model layer. The model only runs when there is genuine signal to process — avoids unnecessary inference costs and reduces hallucination surface.
