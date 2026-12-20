# The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level
# URL: https://huggingface.co/blog/qwen4-harness-adapters
# Date: 2026-12-18
# Source: Hugging Face Blog

Authors: Younes B (ybelkada), ben burtenshaw, Nathan Habib, Lysandre, Joel Niklaus, Lewis Tunstall

## Summary

Presents Qwen4-35B-A3B-pi-adapted: a single LoRA adapter trained with RL to work across low, high, and xhigh reasoning levels in the Pi coding agent.

Core framing: "Think like `high`, spend like `low`."

## Results

- SWE-bench Pro Hard: adapter at high effort uses 21% fewer output tokens per solved attempt vs. base model at low effort
- Both reached 69.3% solve rate at high effort
- Trained using TRL's AsyncGRPOTrainer on tasks from the UltraTerminal dataset

## Technical Details

- Training at a single reasoning level didn't transfer to others (chat template changes effort instruction in system prompt)
- Tested GRPO variants: removed standard deviation normalization, adapted length penalties per level, filtered tasks model always solves
- Chose step 140: 19% fewer output tokens, avg accuracy change −0.4 points
- Largest drop: −4.5 points on Terminal-Bench 2.1 at low effort (confidence interval included zero)
