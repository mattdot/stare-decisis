---
title: "Dhar et al. — Can LLMs Generate Architectural Design Decisions? (2024)"
tags:
  - source
---

## Citation

Rudra Dhar, Karthik Vaidhyanathan, Vasudeva Varma. *Can LLMs Generate Architectural
Design Decisions? — An Exploratory Empirical Study.* IEEE ICSA 2024.
arXiv:2403.01709 [cs.SE], 4 Mar 2024. <https://arxiv.org/abs/2403.01709>

## One-line takeaway

LLMs can generate the *decision* of an ADR from its context — GPT-4 zero-shot produces
relevant, accurate design decisions but below human level; GPT-3.5 few-shot and a
fine-tuned Flan-T5 reach comparable results — so capability trades off against model
scale and adaptation, none yet human-level.

## Summary

- Task: given an ADR's **Context**, generate its **Decision** (authoring, not detecting).
- Regimes: 0-shot, few-shot, fine-tuning, across GPT and T5 models.
- Results: GPT-4 (0-shot) ≈ GPT-3.5 (few-shot) ≈ Flan-T5 (fine-tuned); all fall short of
  human-level generation.
- Framing: positions LLM assistance as a way to bridge slow real-world ADR adoption.

## What it contributes to the thesis

This is the **generation** counterpart to violation *detection* work. It speaks to whether
an agent can **author a [[holding]]** from context — the inverse of the
[[agent-reasoning-loop]] step that derives a new decision when no holding applies. It also
informs the model-quality discussion: the same capability is reachable by a frontier model
zero-shot, a mid model few-shot, or a small model fine-tuned, but human-level authoring
remains open. A holding is only as good as its articulation — see [[holding-quality]].

## Pages it touched

- [[holding]] · [[agent-reasoning-loop]] ·
  [[holding-quality]] · [[open-questions]] · [[reasoning-quality-trend]]
