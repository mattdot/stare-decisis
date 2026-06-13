---
source_url: https://arxiv.org/abs/2512.04273
captured: 2026-06-12
publisher: arXiv (cs.SE) — Tyler Slater
title: "Quantitative Analysis of Technical Debt and Pattern Violation in LLM Architectures (2025)"
---

# Quantitative Analysis of Technical Debt and Pattern Violation in LLM Architectures — Slater

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://arxiv.org/abs/2512.04273> arXiv:2512.04273 [cs.SE], 3 Dec 2025. Under review at
> Journal of Systems and Software.

## What it did

First empirical framework to measure **"Architectural Erosion"** and technical-debt
accumulation in AI-synthesized microservices (vs. the usual functional-correctness
pass@k). Prompted three models — **GPT-5.1, Claude 4.5 Sonnet, Llama 3 8B** — to implement
a standardized Book-Lending Microservice under strict **Hexagonal Architecture**
constraints, then measured violations via Abstract Syntax Tree parsing.

## Findings

- **GPT-5.1: 0% architectural violation rate.** Proprietary frontier models achieved high
  conformance.
- **Llama 3 8B: 80% architectural violation rate** — frequently bypassing interface
  adapters to create illegal circular dependencies between Domain and Infrastructure
  layers.
- **"Implementation Laziness":** open-weights models generated ~60% fewer logical lines of
  code, omitting complex business logic to satisfy token constraints.
- Conclusion: without automated architectural linting, using smaller open-weights models
  for scaffolding **accelerates structural technical debt.**

## Note for this wiki

The cleanest single datapoint that architectural-rule adherence is steeply
scale/quality-dependent: frontier 0% vs small-open 80%. Anchors the model-scale dimension
of the [[reasoning-quality-trend]] and bears on whether a [[holding]] can be reliably
*applied* (conformance) by a given model.
