# Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?
# URL: https://huggingface.co/blog/training-swarms-part-2
# Date: 2026-12-11
# Source: Hugging Face Blog
# Authors: ben burtenshaw (burtenshaw), Kashif Rasul (kashif)

Part 2 of a series on building agent swarms cheaply enough to run locally. Central question: when does letting agents communicate improve answers versus just spending more compute?

## Evaluation Ladder

Communicating teams are compared against:
1. A single solo attempt
2. An independent majority vote
3. pass@n at the same token budget

Clearing the top level means the team does more than pick well from independent answers.

## Key Findings: HiddenBench

Agents with partial, private evidence did better when they shared facts:
- "Facts-only" blackboard scored 36.9% with ordinary messaging
- ~96% with fact forwarding
- Lower scores for independent voting

## Shared vs. Split Information

When every agent sees the same clues, communication helped less. In tests across six benchmarks, debate, blackboards, and coordinators scored at or below the token-matched vote. Splitting documents across agents helped when no single agent could read everything.

## Latency Benefit

Communication can reduce wall-clock time for the same accuracy:
- One preliminary report: drop from ~32 minutes (serial) to ~10 minutes (organization)

## Laptop Experiment

Using a 4-bit Qwen3-4B-Instruct model on 60 questions:
- Visible message board beat the independent vote by 10 questions with split evidence
- With shared evidence, beat the vote by 11 questions
- Hiding the board cut the shared-evidence score from 29 to 17

## Conclusion

A facts-only board helped four agents beat independent voting at the same generation cap. Communication helps most when agents hold private, complementary information. Next steps include testing whether training on successful team conversations improves coordination on new tasks.
