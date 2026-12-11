# Reconstructing molecular structures with AI
# URL: https://openai.com/index/reconstructing-molecular-structures-with-ai/
# Date: 2026-12-10
# Source: OpenAI Blog (Research / Publication)
# Topics: AI research, cryo-EM, structural biology, GPT-6.2 Astra, CryoAnalysisBench

## CryoAnalysisBench

OpenAI introduces this benchmark (built with Ligo Biosciences): 100 tasks covering map reconstruction, atomic model building, and local resolution improvement. Grades agent outputs against expert-produced structures.

## Capabilities: GPT-6.2 Astra

GPT-6.2 Astra reconstructs density maps from raw microscope movies and builds atomic models from maps and protein sequences. "Approached or matched the performance of experts" without specialized software (RELION, Coot).

**Method:** Astra wrote its own processing code for motion correction, particle classification, and refinement. Completed analyses in a few hours for some datasets.

## Results

Half-map resolutions within 0.1 Å of deposited values:
- Apoferritin: 1.50 Å
- β-galactosidase: 1.76 Å
- 20S proteasome: 2.03 Å
- Influenza hemagglutinin trimer: 3.17 Å
- Nitrite reductase: 3.09 Å

Backbone closely matched deposited structures (Cα lDDT ≥ 0.85) in over 80% of complexes.

## Limitations

In some less successful cases, early decisions degraded the rest of the analysis. Better evaluation of intermediate results is needed for reliability.

## Outlook

OpenAI argues AI agents could speed up cryo-EM analysis, help sustain its rapid growth, and eventually contribute to improving the methods themselves. Signals AI moving into full scientific research pipelines, not just assistance.
