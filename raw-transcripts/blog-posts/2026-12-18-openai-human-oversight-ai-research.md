# Staying in the loop: Measuring human oversight of agent-mediated AI research
# URL: https://openai.com/index/human-oversight-of-ai-research/
# Date: 2026-12-18
# Source: OpenAI

Category: Research / Safety and Alignment

## Overview

We believe that people must remain in control of the future—including the future of AI development. If we continue to scale model capabilities without augmenting our capacity for understanding, we risk offloading the key decisions shaping AI to AI itself. Making evidence-based decisions, especially regarding safety and alignment, is important for reducing loss of control risks.

This report builds on recent work sharing findings on the rapid adoption of AI agents to conduct research at OpenAI, and a piece on the importance of preserving human understanding.

## Key takeaways

At OpenAI, agents are not just carrying out experiments for researchers. They increasingly make design decisions that affect what research is testing and how the results should be interpreted.

- Excluding bulk workflows, the number of research design decisions Codex made increased **16× from April to November**, compared with an **8× increase** in traffic.
- As researchers leverage agents to carry out their work, they can struggle to understand the decisions their agents make and the details of the systems they rely on.
- For decisions personally rated most important to get right, researchers correctly selected what their agent had done **51 percent** of the time (a random baseline would yield 33 percent correct).
- When quizzed on how internal research systems work, researchers who joined recently could answer fewer questions than those with longer tenure.
- Agents can enable better oversight: employees in charge of making consequential decisions expressed that agents allowed them to gather relevant information while retaining accountability over the final decision.

## From tasks to decisions

At OpenAI, agents are used extensively to write code, run experiments, and conduct data analysis. In doing so, agents make many implementation decisions to complete the researcher's task. Along the way, agents may also make decisions that alter what an experiment is testing and, as a result, how the results should be interpreted.

To measure the frequency of agent-driven design decisions, researchers applied a prompted classifier over 150,000 internal context windows spanning April 1 through November 30. Due to the increased adoption of agents, Codex made 16× more design decisions in November than in April. Among research staff, 20 percent of all conversations contained at least one agent-driven design decision.

Design decisions were categorized into five levels:
- **L1 - Individual judgment:** a single degree of research freedom (e.g., setting a hyperparameter)
- **L2 - Methodological judgment:** a small number of degrees of freedom
- **L3 - Experimental design:** choices that affect what the experiment tests
- **L4 - Research strategy:** choices affecting what problem is being solved
- **L5 - Scientific judgment:** conclusions drawn from results

## Measures of human oversight and understanding

### Oversight of agent-driven decisions

Researchers were asked to review agent actions in a qualitative study. Key findings:

- Agents commonly made design decisions without flagging them to researchers
- Researchers reported difficulty tracking what their agents had done across long sessions
- When researchers did notice design decisions, they often accepted them without deep scrutiny due to time pressure

### Understanding of systems

A quiz on internal research systems showed:
- Recently hired researchers (< 1 year) answered correctly on 38% of questions
- More tenured researchers answered correctly on 61% of questions
- Performance on the quiz correlated with ability to identify agent mistakes in practice

## A qualitative study of consequential decision-making

For the highest-stakes decisions—those that researchers reported as most important—51% correct identification of agent actions represents a meaningful gap. This suggests researchers are operating with limited information about what their automated collaborators are actually doing.

However, agents also appear to improve oversight in some ways. Researchers making consequential decisions reported using agents to quickly gather information from many sources, which let them make better-informed final decisions.

## Conclusion

Understanding what our agents are doing is a prerequisite to making good decisions about AI development. The gap between agent action and researcher understanding is a signal worth taking seriously. We are exploring tools to make agent behavior more transparent and legible to human researchers, and sharing this research as a step toward building the field's understanding of how AI agents interact with human oversight.
