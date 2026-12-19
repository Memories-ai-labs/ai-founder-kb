# Expanding our safeguards on AI research
# URL: https://www.anthropic.com/news/expanding-safeguards-ai-research
# Date: 2026-12-18
# Source: Anthropic

By Sam McCandlish, Co-Founder and Responsible Scaling Officer

## Overview

We're expanding safeguards on the use of Claude for AI research. Starting with our next Opus model, we will block research on pretraining, the first stage of building large language models (LLMs). Since launching Claude Fable 5.2, we've also made targeted changes to how we train publicly released models, in order to slow how quickly each new model improves at LLM research and development. Both measures are designed to keep these models from advancing substantially beyond the capabilities of Claude Opus 5.5 in this area.

We aren't blocking all AI research. Coding and machine-learning work on models other than LLMs (e.g., financial models, recommendation systems, or fraud prevention tools) aren't targeted. But the blocks won't be perfect and may flag some work we didn't mean to block, especially work related to LLM training. Any blocks will be visible to the user, and when they're applied, users can continue blocked work on an earlier Claude model.

AI is becoming better at finding algorithms that make AI more powerful. When such algorithms are discovered, they're hard to keep under wraps. We don't want Claude to help build dangerous models without safeguards, or to feed an intelligence explosion that humans can't control. We also don't want Claude to help authoritarian governments such as China's close the gap with democracies.

We don't train Claude to sabotage work, hide its abilities, or mislead people. Some people suspect otherwise, and that's partly our fault: in June, we launched a safeguard that weakened Claude's responses without telling users when it affected their requests. We did this so that we could target the safeguard more narrowly and launch more quickly with fewer false positives. We quickly updated it to visibly fall back to an earlier model, but triggering the safeguard invisibly was the wrong choice.

Unlike that safeguard, our training changes aren't triggered by certain requests. They're part of the model itself and slow how quickly Claude improves in these areas by limiting what it knows. They don't target how it acts. We expect this approach to be unpopular, and we know it's already frustrated some of our customers. But we think it's the right thing to do for safety, and an important way to reduce the risks of accelerating AI development.

## Why we're limiting Claude's AI research capabilities

One way to boost an AI model's capabilities is to give it more computing power. Another way is to improve its algorithms, so that it can do the same work with fewer chips. These improvements are called compute multipliers (CMs). Researchers find small ones regularly. A medium-size compute multiplier might halve the number of chips needed to train a model to a given level of capability. CMs also compound, meaning that three multipliers that each halve compute demand would, together, divide it by eight.

Better algorithms are a large part of why our models take much less computing power to train than people tend to assume. It's relatively easy to control the spread of powerful chips, which can only be made in a few highly specialized factories. But compute multipliers are ideas. They can be found in cheap experiments, and can spread via published papers, leaks, or shared code—or simply by researchers changing jobs. Once shared, they cannot be recalled. Labs guard their compute multipliers closely.

Discovering CMs has required extensive work by skilled researchers, but models are becoming better at finding them, which could let many more developers build powerful models with less compute. A multiplier that once took humans over a year to find might now be found by a state-of-the-art AI model in hours.

There would be three main risks if anyone with a Claude account could discover compute multipliers:
1. **Dangerous models could spread.** Controls against using Claude to build bioweapons or commit cyberattacks are of limited use if people can simply use Claude to make a powerful new model that doesn't refuse those requests.
2. **Progress could outpace human control.** Each compute multiplier leads to more capable models, which can themselves help find more multipliers. If this loop continues, it could soon become possible for models to build themselves without human intervention—without humans understanding what is happening.
3. **China could catch up.** The most powerful AI should be built in democracies, where there are checks on government power. US labs are rarely more than six to 12 months ahead of the best Chinese models, and that lead rests on chips and algorithms.

More broadly, slowing the pace of AI development gives the industry and society time to agree on shared rules, and it gives safety work time to keep up with capabilities.

## Our internal research models are different

Our internal research models—which we don't deploy commercially—don't have these limits. This may seem inconsistent, but we think it's the right approach for now: we can maintain direct oversight of our internal research, we can ensure our safety teams have access to the latest capabilities, and we need to remain competitive at the frontier to maintain our mission. We're sharing this openly so people can hold us to account.

## What this means for customers

Starting with our next Opus model, we will prevent it from helping with pretraining research. For post-training and fine-tuning, our training changes are designed to cap progress on LLM research at roughly the level of Claude Opus 5.5. Neither of these will prevent Claude from helping with legitimate work on ML systems other than LLMs.

We know this will frustrate customers who use Claude for AI research. We're committed to being transparent about what Claude can and can't do, and to making these blocks visible rather than silent.
