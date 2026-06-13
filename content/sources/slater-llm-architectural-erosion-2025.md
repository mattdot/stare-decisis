---
title: "Slater — Technical Debt & Pattern Violation in LLM Architectures (2025)"
tags:
  - source
---

## Citation

Tyler Slater. 2025. *Quantitative Analysis of Technical Debt and Pattern Violation in Large
Language Model Architectures.* arXiv:2512.04273 [cs.SE], 3 Dec 2025 (under review, JSS).
<https://arxiv.org/abs/2512.04273>

## One-line takeaway

The cleanest scale datapoint in the corpus: asked to build a service under strict Hexagonal
Architecture, **GPT-5.1 produced 0% architectural violations while Llama 3 8B produced 80%** —
architectural-rule adherence is steeply scale/quality-dependent.

## Summary

- First empirical framework for "Architectural Erosion" in AI-synthesized microservices
  (beyond functional pass@k), measured via AST parsing.
- Models: GPT-5.1, Claude 4.5 Sonnet, Llama 3 8B, building a Book-Lending Microservice.
- **GPT-5.1: 0% violations; Llama 3 8B: 80%** (illegal circular Domain↔Infrastructure
  dependencies, bypassed adapters).
- "Implementation Laziness": open-weights models wrote ~60% fewer logical lines, omitting
  business logic.
- Without automated architectural linting, small open models accelerate structural debt.

## What it contributes to the thesis

The strongest single rebuttal to "model quality doesn't matter": whether an agent can
**apply/conform to** a [[holding]] is sharply scale-dependent. Anchors the model-scale axis
of the [[reasoning-quality-trend]] and motivates [[decision-fitness-function]] (automated
enforcement) as the safety net the paper says is missing.

## Pages it touched

- [[reasoning-quality-trend]] · [[decision-fitness-function]] · [[holding-quality]] ·
  [[vo-slm-reasoning-depth-2026]]
