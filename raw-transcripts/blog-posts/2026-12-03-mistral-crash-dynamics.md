# Introducing Mistral Crash Dynamics
# URL: https://mistral.ai/news/mistral-crash-dynamics/
# Date: 2026-12-03
# source: Mistral AI

Category: Physics Foundation Model (Forged models family)
Reading time: 15 min

---

Mistral Crash Dynamics (Crashtral) is Mistral's first physics foundation model. It predicts how a vehicle structure deforms during a frontal impact and transfers learning across vehicles. Early preview available; open weights planned for January 2027.

**Training:** 40,000 full-vehicle crash simulations across 8 vehicles. Largest version: 1.5B parameters.

**Speed & accuracy:** Produces predictions in seconds vs. hours on HPC clusters for full finite element simulations. Millimeter-scale accuracy reported.

**Generalization:** Largest model beats 8 single-vehicle specialist models on displacement and plastic strain; matches them on stress. Scaling trends similar to language models.

**Adaptation:** For new vehicles or finer meshes, requires up to 18x fewer simulations than training from scratch.

**Architecture:** Represents vehicle mesh as a few thousand tokens (nodes, elements, parts) with special tokens for welds and joints. Handles production-scale meshes >20M nodes.

**Industry:** Stellantis evaluating against their crash data. TCS exploring collaboration. Customers can fine-tune via Mistral Forge while keeping data private.

**Future plans:** Larger model (side/rear/other load cases), extension to aerodynamics and thermal management, open engineering benchmarks with NVIDIA.
