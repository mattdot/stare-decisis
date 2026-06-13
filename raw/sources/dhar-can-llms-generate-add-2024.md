---
source_url: https://arxiv.org/abs/2403.01709
captured: 2026-06-12
publisher: arXiv (cs.SE) — Dhar, Vaidhyanathan, Varma
title: "Can LLMs Generate Architectural Design Decisions? (2024)"
---

# Can LLMs Generate Architectural Design Decisions? — An Exploratory Empirical Study

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://arxiv.org/abs/2403.01709> arXiv:2403.01709 [cs.SE], 4 Mar 2024. Accepted to
> IEEE ICSA 2024 (Research Track). CC BY 4.0. Authors: Rudra Dhar, Karthik
> Vaidhyanathan, Vasudeva Varma.

## What it did

An exploratory study on whether LLMs can **generate the Decision of an ADR given its
Context** — i.e., author the design decision from the surrounding forces. Used GPT-based
and T5-based models under three regimes: **0-shot, few-shot, and fine-tuning.**

## Findings

- **0-shot:** state-of-the-art models such as **GPT-4** generate relevant and accurate
  design decisions — but **fall short of human-level performance.**
- **Few-shot:** more cost-effective models like **GPT-3.5** achieve similar outcomes.
- **Fine-tuning:** smaller models such as **Flan-T5** yield comparable results after
  fine-tuning.

## Conclusions

LLMs can generate design decisions, "but further research is required to attain
human-level generation and establish standardized widespread adoption." Framed against
the slow real-world adoption of ADRs (time constraints, inconsistent uptake), LLM
assistance is positioned as a way to bridge the adoption gap.

## Note for this wiki

This is the **generation** counterpart to violation *detection* work. It bears on whether
an agent can author a [[holding]] from context, and on the model-scale thread (frontier
0-shot ≈ smaller few-shot ≈ fine-tuned small) — capability trades off against model size
and adaptation, none yet at human level.
