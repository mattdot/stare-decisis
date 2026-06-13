---
title: "Vo et al. — Reasoning Depth of Small Language Models in Software Architecture (2026)"
tags:
  - source
---

## Citation

Ha Vo, Nhut Tran, Khang Vo, Phat T. Tran-Truong, Son Ha. 2026. *Exploring the Reasoning
Depth of Small Language Models in Software Architecture.* arXiv:2603.07091 [cs.SE], 7 Mar
2026. Accepted at ICSA 2026. <https://arxiv.org/abs/2603.07091>

## One-line takeaway

A scaling curve *within* small models: above ~**3B parameters**, models show robust
zero-shot ADR-generation capability; **sub-2B** models do not — and their high "diversity"
is usually hallucination, not exploration.

## Summary

- Benchmarks 10 SLMs (<7B) on ADR generation across Technical Compliance and Semantic
  Diversity.
- **Significant reasoning gap at ~3B params**; sub-2B gain most from fine-tuning but
  compliance gains aren't guaranteed.
- Few-shot prompting is an effective calibration mechanism for some mid-sized models.
- High semantic diversity in off-the-shelf small models correlates with **hallucination**.

## What it contributes to the thesis

Maps the gradient inside the small-model band, complementing
[[slater-llm-architectural-erosion-2025|Slater]]'s frontier-vs-small contrast. Together they
fix the model-scale dimension of the [[reasoning-quality-trend]] and caution that a holding's
*author* and *applier* must clear a capability threshold.

## Pages it touched

- [[reasoning-quality-trend]] · [[holding-quality]] · [[slater-llm-architectural-erosion-2025]]
