---
source_url: https://medium.com/@jsanca/dont-just-document-success-why-your-team-needs-engineering-failure-records-559eed2b97c3
captured: 2026-06-12
publisher: Medium (Jsanca)
title: "Why Your Team Needs Engineering Failure Records (Jsanca)"
---

# Don't Just Document Success: Why Your Team Needs Engineering Failure Records — Jsanca

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://medium.com/@jsanca/dont-just-document-success-why-your-team-needs-engineering-failure-records-559eed2b97c3>
> 2026-05-27.

ADRs capture the **final decision** but usually miss "the failed experiments that made the
final decision obvious." In software we clean up the story — delete the prototype, squash
commits, remove the failed branch — and most of that learning disappears. Six months later
someone asks "why don't we just generate the final model directly?" and, if the failed
experiment was never documented, the team repeats the mistake.

## What software can learn from science

A failed experiment is not wasted: it disproves a hypothesis, reveals a wrong assumption,
prevents others walking into the same dead end. The failure becomes part of the knowledge
trail.

## Proposed companions to the ADR

- **ADR** — Architecture Decision Record — documents an accepted decision.
- **EXP** — Experiment Record — documents a hypothesis, experiment, and observed result.
- **EFR** — Engineering Failure Record — documents a reasonable attempt that failed, why it
  failed, and what was learned.

"This should not become bureaucracy. Not every failed branch deserves a document … But some
failures are too valuable to lose."

## Example EFR (verbatim structure)

EFR-0001: Direct Agent Generation of Final Content Models — Context / Hypothesis / Attempt /
Observed Result / **Failure Mode** / **Why It Failed** / **What We Learned** / Better Next
Attempt / Status. The case: an AI agent was asked to generate the final JSON model directly;
output looked complete but ignored the real schema, naming conventions, validation rules,
and architectural boundaries. "The agent optimized for plausibility instead of
architectural correctness." Lesson: the agent should generate an intermediate proposal to be
validated and transformed, not final artifacts directly.

## Why now

"Especially important in the age of AI-assisted development. Coding agents can generate
plausible code very quickly … that does not mean the approach is architecturally correct."
Some failures aren't visible at the syntax level: the code uses the wrong layer, bypasses
the right abstraction, solves the local problem while damaging the global architecture. "The
most dangerous engineering mistakes are not always the ones that fail loudly. Sometimes they
compile. Sometimes they pass tests. Sometimes they look elegant."
