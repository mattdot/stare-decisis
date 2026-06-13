---
title: "Zimmermann — Seven Architectural Decision Making Fallacies (2025)"
tags:
  - source
---

## Citation

Olaf Zimmermann. *Seven Architectural Decision Making Fallacies (and Ways Around Them).*
ozimmer.ch, 2025-09-01 (updated 2025-10-27).
<https://ozimmer.ch/practices/2025/09/01/ADMFallacies.html>

## One-line takeaway

Seven recurring biases that corrupt architectural decisions — including a bonus **"AI
über-confidence"** fallacy — plus countermeasures, two of which (explicit confidence levels;
a review due date) directly shape what a good [[holding]] should carry.

## Summary

- The fallacies: **blind flight** (skip context/NFRs); **following the crowd**; **anecdotal
  evidence**; **blending whole/part or class/instance**; **abstraction aversion** (concepts,
  tech, products in one mashup ADR); **golden hammer**; **time dimension deemed irrelevant**
  (architectures don't drift — false).
- **Bonus: AI über-confidence ("Sorcerer's Apprentice")** — using generated design advice
  without QA; bake a fallacy into a prompt and a "stochastic parrot" reflects it back.
- Countermeasures: SMART NFRs as criteria; make tradeoffs and **confidence levels** explicit;
  **divide and conquer** (separate pattern from technology/product ADRs); **look back and
  think ahead** — set a **review due date**, add a time dimension to consequences, re-run old
  evaluations before reusing them.

## What it contributes to the thesis

The "time dimension" fallacy and its review-due-date countermeasure are a direct argument
that holdings must be **re-validated over time**, not applied forever — grounding
[[overruling]] and the staleness failure mode in the [[agent-reasoning-loop]]. "Abstraction
aversion / divide and conquer" sharpens [[decision-triage]] and [[holding-quality]] (one rule
per decision). The AI über-confidence fallacy is the named source for
[[ai-architectural-overconfidence]].

## Pages it touched

- [[ai-architectural-overconfidence]] · [[overruling]] · [[holding-quality]] ·
  [[decision-triage]] · [[agent-reasoning-loop]] · [[olaf-zimmermann]]
