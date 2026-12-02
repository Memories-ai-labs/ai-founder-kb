# Harness Engineering Through Configuration: What VAKRA Taught CUGA
# URL: https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra
# Date: 2026-12-01
# Source: Hugging Face Blog (IBM Research)

**Authors:** Segev Shlomov, Ankita Naik, Harold Ship, Anupama Murthi, Hamid Adebayo, Erez Bilgory, Asaf Adi, and Merve Unuvar (IBM Research)

## Summary

The authors tested CUGA, IBM's open-source agent, on the VAKRA benchmark using the open-weight model GPT-OSS-120B. Without changing the model, they improved the agent's harness (how it selects tools, runs multistep tasks, and produces answers). CUGA now beats a LangGraph ReAct reference agent on all four VAKRA capabilities. On multihop tasks, success rate rose from 19% to 52.8%.

## Key configuration changes

1. **Native function calling:** a second execution mode in which the agent makes one tool call, checks the result, and then chooses the next step. Helped most with multihop tasks (~45% of gain).
2. **A configurable shortlister:** narrows a large tool catalog to a few candidates before the model chooses, using an LLM, embedding search, or a hybrid (~30% of gain).
3. **A final-answer pipeline:** enforces a strict output format, applies deterministic cleanup, and uses retry gates so the answer can be scored even when a run fails (~20% of gain).

## Limits

- Frontier models still lead on most capabilities
- Some first-run scores are estimates
- Results come from one benchmark and one model

The changes were merged into the open-source cuga-agent repository as configuration options.
