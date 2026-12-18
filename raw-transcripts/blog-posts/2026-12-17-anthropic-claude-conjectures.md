# Introducing Claude Conjectures
# URL: https://www.anthropic.com/conjectures
# Date: 2026-12-17
# source: Anthropic

Claude Conjectures: Our scientists have been working with Claude to search public scientific data for noteworthy patterns. This has produced tens of thousands of candidate discoveries in biology. Today, we're sharing the most promising ideas in an open catalog and providing up to $100 million in grants so that scientists can pursue them.

Published Dec 17, 2026 — Category Announcements — Team Science — Topics: Discovery, Life sciences, Funding, Open source

---

## Introduction

Over the past two months, our molecular biology team has worked with teams of Claude agents to make tens of thousands of candidate discoveries. The agents analyzed publicly available genomics data, using existing techniques and new ones developed with our team. We're now sharing a curated list of several hundred of these candidates as Claude Conjectures: an open catalog in which researchers can examine the evidence behind each one and take up those they find compelling for further research. We're also starting a grant program, providing up to $100 million in funding for scientists to pursue these conjectures.

The catalog spans the tree of life. It includes conjectures about:
- Genetic codes that are read eight letters at a time rather than three, challenging one of biology's most basic rules
- A previously overlooked gene that's active in the human brain, a rare find in recent years
- Naturally occurring gene editors that could potentially be turned into tools for medicine
- A form of RNA splicing in human cells that might contribute to some postviral autoimmune diseases
- A new family of olfactory receptors that might resolve the long-standing question of why sharks have such a keen sense of smell

We use the term conjectures to mean statements that are supported by strong evidence, but that haven't been confirmed by experiment. They're more developed than hypotheses, and each has been refined by our human scientists. Each Claude Conjecture puts forth a specific claim, describes the evidence for it, explains why it could be important, and suggests ideas for further research.

We've also begun testing some of the conjectures in our own lab. We have preliminary evidence supporting four of them, involving:
- A new family of RNA-guided enzymes that cut DNA
- The likely role of a bacterial enzyme that has puzzled scientists for 50 years
- A DNA-cutting enzyme in corals
- What might be the first described "self-splicing" proteins in animals

We report the evidence from these tests in a technical paper that we're also posting today. Claude Conjectures gives the first hint of a new era in biology in which ideas are plentiful. Our scientists noted that they'd normally be lucky to come up with a handful of comparably strong ideas in a year.

---

## Making Conjectures with Claude

We ran teams of thousands of Claude agents across publicly available data on genomes and protein structures. We usually gave the agents only high-level guidance, asking them to look for "anything that looks novel, unusual, or unprecedented that would, if true, change our understanding of biology or provide us with a lead for a new tool." The agents organized themselves, with some coordinating the work and others brought in briefly for specialist jobs. Many of these searches are still running.

The agents found leads in several ways:
- Some ran custom analyses, such as searching for repeat patterns in DNA or for signs of known DNA-binding enzymes
- Some ran models that predict how molecules fold and fit together
- Many drew on our team's database of protein and DNA data, called mgdb, which lets agents look up billions of proteins and the DNA around them. We're making a public version available today as a connector for Claude.

One of the key methods Claude used is what we call "genome gazing." We provide Claude with up to 64,000 letters of raw DNA from public databases and ask it to identify noteworthy patterns without using any specialist software. From the sequence alone, recent models are often able to tell the structure, and sometimes even the function, of the proteins the DNA encodes.

Another method is to find distant relatives among proteins by looking at their shapes, which can be similar even when their sequences are not. Working with our team, Claude developed an algorithm that matches the accuracy of the slow tools at nearly the speed of the fast ones. We're releasing this algorithm today as an open-source tool called VIA-align.

Even for agents, the process of discovery often involved teamwork and serendipity. One agent was wrapping up a search for salt-gland genes in sharks when it noticed an overlooked group of genes active in a shark's nose. In another case, one team of agents had identified an interesting bacterial protein with no known target, and another was looking into unexplained edits in insect DNA. Together, their findings suggest a possible naturally occurring gene editor. In a third case, an agent set out to disprove a claim about sloths' antibodies and instead stumbled on signs of unusual antibodies in hippos.

When an agent finds an interesting lead, other agents critique it. They then evaluate its novelty and how well the evidence supports the lead by reading through and citing the openly available scientific literature. From there, they attempt to reproduce the analysis, and another group of agents grades how important the lead would be if true. If a lead does well on these checks, the agents post it in a forum that our science team monitors, often tagging the people they expect to be most interested. Our scientists then engage with the leads they find most promising, requesting clarification, suggesting further analyses, and challenging the agents' reasoning. This back-and-forth refines a lead into a conjecture: an idea that at least one scientist on the team believes is well supported and worth testing.

---

## Conjectures Across the Tree of Life

These conjectures concern bacteria, archaea, viruses, fungi, plants, and animals, as well as topics from the chemistry of DNA to the origins of complex cells to human disease. Some conjectures suggest that biology's basic rules are more flexible than we realized. Others identify completely new molecular machines or pathways. Still others suggest new approaches to medicine or biotechnology.

---

## Working with the Scientific Community

We've begun testing some of the conjectures in our own lab, and we're offering grants to researchers with the relevant expertise to design and conduct experiments. The catalog is open: anyone can browse the conjectures, examine the evidence, and—with the relevant expertise—apply for a grant to test one.

---

## How to Apply

Scientists can apply for grants with a form found alongside each conjecture on the catalog website. We're offering up to $100 million total in grants.

---

[NOTE: The full interactive catalog with all hundreds of conjectures, evidence summaries, and grant application forms is at https://www.anthropic.com/conjectures]
