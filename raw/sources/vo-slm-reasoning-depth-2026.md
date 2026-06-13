---
source_url: https://arxiv.org/abs/2603.07091
captured: 2026-06-12
publisher: arXiv (cs.SE) — Vo, Tran, Vo, Tran-Truong, Ha
title: "Exploring the Reasoning Depth of Small Language Models in Software Architecture (2026)"
---

# Exploring the Reasoning Depth of Small Language Models in Software Architecture — Vo et al.

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://arxiv.org/abs/2603.07091> arXiv:2603.07091 [cs.SE], 7 Mar 2026. Accepted at
> ICSA 2026. CC BY 4.0.

## What it did

Benchmarked **10 small language models (<7B parameters)** on Architectural Decision Record
generation, with a multi-dimensional framework scoring **Technical Compliance** and
**Semantic Diversity**. Motivated by SE 2.0 — wanting locally hosted, privacy-preserving
architectural assistants.

## Findings

- **Significant reasoning gap by scale:** models above the **3B-parameter threshold** show
  robust zero-shot capability; **sub-2B** models do not.
- Sub-2B models show the strongest BERTScore gains from fine-tuning, but compliance
  improvements are not guaranteed.
- Few-shot prompting is an effective calibration mechanism for select mid-sized models with
  short context windows (contrary to context-saturation assumptions).
- **High semantic diversity in off-the-shelf small models often correlates with
  hallucination, not productive exploration.**

## Note for this wiki

Establishes a scaling curve for architectural reasoning right in the small-model band.
Complements [[slater-llm-architectural-erosion-2025|Slater]] (frontier vs small) by mapping
the gradient *within* small models. Feeds the model-scale dimension of the
[[reasoning-quality-trend]].
