---
title: "Konishi — ADRs: Templates and Operational Patterns"
tags:
  - source
---

## Citation

Hidekazu Konishi. *Architecture Decision Records: Templates and Operational Patterns.*
2026-05-08.
<https://hidekazu-konishi.com/entry/architecture_decision_records_templates_and_operations.html>

## One-line takeaway

ADRs fail for **operational**, not format, reasons — "Decision Documentation Theater" — and
the cure is an operating model: where records live, when they're written, who reviews,
and what happens when the world moves on.

## Summary

- Four real goals: preserve **rationale** (not just choice); **force** a decision to be
  made; distribute knowledge; stop relitigating settled questions.
- Failure comes from choosing a format but not an operating model; storing ADRs away from
  code; documenting trivial or cosmic decisions but skipping the **load-bearing** ones.
- Three formats: Nygard (small, immutable), MADR (RACI roles, required options), Y-Statement
  (one-sentence log).
- Lifecycle: Proposed → Accepted → Deprecated / Superseded; "the truth of the architecture
  is the full chain of ADRs, not the latest one." Quarterly review cadence; link from code
  at each seam; maintain an index.
- "The why behind decisions matters more, not less, when AI agents draft increasing
  fractions of the code."

## What it contributes to the thesis

The operating-model lens is the missing-half of [[decision-record]] practice: a holding is
worthless unless it's retrievable and applied. "Stop relitigating settled questions" is the
human version of the [[agent-reasoning-loop]]; load-bearing-vs-trivial maps to
[[decision-triage]] and [[holding-quality]]; the supersession chain supports [[overruling]].

## Pages it touched

- [[architectural-decision-record]] · [[decision-record]] · [[decision-triage]] ·
  [[holding-quality]] · [[overruling]] · [[agent-reasoning-loop]] · [[madr]]
