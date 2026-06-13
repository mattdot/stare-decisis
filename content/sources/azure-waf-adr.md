---
title: "Azure Well-Architected Framework — Maintain an ADR"
tags:
  - source
---

## Citation

Microsoft Learn — Azure Well-Architected Framework. *Maintain an architecture decision
record (ADR).* Updated 2026-04-13.
<https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record>

## One-line takeaway

A vendor-grade ADR standard: capture only **architecturally significant** decisions,
record a **confidence level**, and treat the log as **append-only** — supersede, never edit.

## Summary

- "Your architecture is the accumulation of its decisions." Capture key decisions and the
  alternatives ruled out, for architecturally significant requirements only.
- **Append-only log:** don't edit accepted records; write a new record that supersedes and
  link the two, preserving the history of thinking.
- Record anatomy: problem + context, options, decision outcome with tradeoffs,
  **confidence level**, status (Proposed / Accepted / Superseded).
- "A record without justification loses its value over time as stakeholders can't evaluate
  whether the decision still applies when circumstances change."
- Store openly with the workload docs as a single source of truth.

## What it contributes to the thesis

A strong articulation of [[decision-triage]] (architectural-significance filter) and a
concrete **confidence-level** field that informs [[holding-quality]]. Its strict
append-only stance is one pole of the [[open-questions|immutability question]] — contrast
with [[joelparkerhenderson-adr-examples|Joel Parker Henderson's]] "mutability has worked
better."

## Pages it touched

- [[architectural-decision-record]] · [[decision-record]] · [[decision-triage]] ·
  [[holding-quality]] · [[overruling]] · [[open-questions]]
