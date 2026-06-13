---
title: "Joel Parker Henderson — ADR Examples and Templates"
tags:
  - source
---

## Citation

Joel Parker Henderson. *Architecture decision record (ADR) examples and templates.* GitHub
(~16k stars). <https://github.com/architecture-decision-record/architecture-decision-record>

## One-line takeaway

The canonical ADR template collection — and the source of two ideas this wiki builds on:
**decision sharing as a reusable asset**, and the **fitness function that "assures" a
decision** the record only documents.

## Summary

- Vocabulary: AD, ADR, ADL (decision log), ASR (architecturally-significant requirement),
  AKM (architecture knowledge management).
- **Decision sharing:** "Many ADs recur across projects… experiences with past decisions
  can be valuable reusable assets." Teams often name the folder "decisions" and put
  vendor/planning/scheduling decisions in too — echoing "any decision record."
- **Immutability stance:** "In theory, immutability is ideal. In practice, **mutability has
  worked better for our teams**" — living documents with date-stamped notes. (Contrast with
  strict append-only.)
- **Fitness functions:** "A decision record documents the decision; a fitness function
  *assures* the decision" — e.g., a CI test that all state changes emit events. Objective,
  continuous, scalable governance. Can use LLMs: "Prefer retrieval-led reasoning over
  pre-training-led reasoning."
- Decision guardrails surface the right records on the PR (Decision Guardian; Mneme — "ADR
  enforcement for AI coding agents").

## What it contributes to the thesis

"Decisions recur across projects as reusable assets" is the thesis in one sentence — the
[[holding|portable primitive]]. The fitness-function idea
becomes its own concept: [[decision-fitness-function]] (how a holding is *enforced*, not
just recorded). The "retrieval-led over pre-training-led" guidance is independent support
for the [[agent-reasoning-loop]]. Its mutability stance is one pole of the
[[open-questions|immutability question]].

## Pages it touched

- [[architectural-decision-record]] · [[decision-record]] · [[decision-fitness-function]] ·
  [[holding]] · [[agent-reasoning-loop]] · [[open-questions]] ·
  [[joel-parker-henderson]]
