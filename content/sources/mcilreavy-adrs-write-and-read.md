---
title: "McIlreavy — ADRs That People Actually Write and Read"
tags:
  - source
---

## Citation

Paul McIlreavy. *Architecture Decision Records That People Actually Write and Read.*
2025-12-23. <https://m7y.me/post/2025-12-23-architecture-decision-records/>

## One-line takeaway

"An ADR is a record of a fork in the road and why you went left." The point is **context,
not conclusions** — and the Alternatives section is the most important part.

## Summary

- ADRs make debate productive, not closed: "here's what we knew, what we optimised for, what
  we traded off" — so future conversation focuses on *what changed*.
- **Alternatives** is the most important section (proves the decision space was explored);
  **Reasoning** needs specifics not vibes; **Consequences** must include negatives;
  **Deciders** means deciders (so you know who to ask, not to blame).
- Write the ADR *during* the decision (after is archaeology); better, draft *before* to
  structure the discussion.
- When to write: difficult/expensive to reverse, likely to be questioned, part of a repeated
  pattern, or compliance-relevant. "The best ADRs are the ones you're grateful to find."
- "A decision that was reasonable given the information available at the time doesn't become
  wrong because circumstances changed."

## What it contributes to the thesis

"Context, not conclusions" is exactly why a [[holding]] captures the *rule and its
conditions*, not just the choice. The when-to-write heuristic is a clean [[decision-triage]]
test, and "doesn't become wrong because circumstances changed" frames [[overruling]] as
evidence-driven, not retroactive blame.

## Pages it touched

- [[architectural-decision-record]] · [[decision-record]] · [[decision-triage]] ·
  [[holding-quality]] · [[overruling]]
