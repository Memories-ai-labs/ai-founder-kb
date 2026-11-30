# AutoFA: Towards Targeted AI Improvement
# URL: https://huggingface.co/blog/nvidia/autofa
# Date: 2026-11-30
# Source: Hugging Face Blog (NVIDIA)

**Authors:** Andrea Santilli, Meriem Boubdir, Alexey Gronskiy, Martina G. Vilas, Ferenc Galko, Jakub Słowikowski, Alice Gatti, Michal Zawalski, Dongyang Fan, Seph Mard, Pablo Ribalta, Besmira Nushi (NVIDIA Research)

## Summary

AutoFA is NVIDIA's open-source failure analysis toolkit for AI models. It addresses a core gap in benchmarking: aggregate scores show that a model fails but not *why*, and different root causes require different fixes.

## The Problem

Standard benchmarks tell you a model got 70% on chart-QA, but not whether failures came from:
- The model misreading the chart (a vision problem)
- The model exploiting evaluation shortcuts (a training problem)
- The reference answer being wrong (a dataset problem)

Each cause needs a different remedy. AutoFA provides structured diagnostics.

## Two Core Methods

### Top-Down Classification
Assigns each failed attempt one primary cause from a fixed taxonomy (adapted from Scale AI's taxonomy paper). Also assigns fault: model, harness, or task/grader.

### Bottom-Up Discovery
A coding agent finds failure modes not in the taxonomy and turns them into reusable Python detectors. These detectors persist across runs and checkpoints.

## Results

Compared to a one-pass coding-agent baseline:
- AutoFA found more valid failure modes
- Explanation adherence: 78–90% (AutoFA) vs 60–69% (baseline)
- Taxonomy v1 adds 13 failure modes
- Found incorrect reference answers in CharXiv benchmark

## Example Failure Modes Found

**Chart-QA:** Model correctly reads chart values but names an answer anyway, because it assumes benchmark questions always have exactly one correct answer (a training distribution artifact).

**Code agent:** Agent invents a constraint the task never specified and defends it against its own tests (a hallucination of task requirements).

## Roadmap

- Link failures to training data and reward signals
- Harness-specific failure analysis
- Capability-level (not just task-level) analysis
- Community-contributed failure modes via GitHub

## Significance for AI Founders

AutoFA formalizes a debugging methodology for AI products. The key insight: failure analysis should be systematic and reusable across model versions, not ad-hoc. Teams building AI products on top of foundation models can apply this framework to understand *why* their LLM-powered features fail before iterating on prompts or fine-tuning.

**Code:** github.com/NVIDIA/AutoFA
