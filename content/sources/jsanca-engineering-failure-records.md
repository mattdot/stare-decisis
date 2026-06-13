---
title: "Jsanca — Engineering Failure Records (EFR)"
tags:
  - source
---

## Citation

Jsanca. *Don't Just Document Success: Why Your Team Needs Engineering Failure Records.*
Medium, 2026-05-27.
<https://medium.com/@jsanca/dont-just-document-success-why-your-team-needs-engineering-failure-records-559eed2b97c3>

## One-line takeaway

ADRs record the decision that won; they miss "the failed experiments that made the final
decision obvious" — so teams repeat dead ends. Capture failures as first-class records too.

## Summary

- In software we clean up the story (delete the prototype, squash commits), and the learning
  disappears. A failed experiment disproves a hypothesis and prevents others repeating it.
- Proposes companions to the ADR: **EXP** (experiment record) and **EFR** (engineering
  failure record — a reasonable attempt that failed, why, and what was learned).
- Not bureaucracy — "some failures are too valuable to lose."
- AI angle: coding agents generate plausible code fast, but "the agent optimized for
  plausibility instead of architectural correctness" — failures that compile, pass tests,
  look elegant, yet use the wrong layer or bypass the right abstraction.

## What it contributes to the thesis

A decision-record *type* this wiki should recognize beyond the architectural one — reinforcing
[[decision-record|"architecture is just one decision type"]] and feeding [[decision-triage]]
(some failures clear the bar for a holding-like record). The "optimized for plausibility, not
correctness" failure is concrete evidence for [[ai-architectural-overconfidence]] and the
need for [[decision-fitness-function|enforcement]].

## Pages it touched

- [[decision-record]] · [[decision-triage]] · [[ai-architectural-overconfidence]] ·
  [[decision-fitness-function]]
