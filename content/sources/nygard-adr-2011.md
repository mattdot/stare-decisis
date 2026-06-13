---
title: "Nygard — Documenting Architecture Decisions (2011)"
tags:
  - source
---

## Citation

Michael Nygard. *Documenting Architecture Decisions.* 2011.
<https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions>

## One-line takeaway

Capture each architecturally significant decision in a short, versioned record —
context, decision, status, consequences — so future readers understand *why*, not just
*what*.

## Summary

- Introduces the **Architectural Decision Record (ADR)**: a lightweight,
  one-decision-per-file document stored alongside the code.
- Standard sections: **Title, Status, Context, Decision, Consequences.**
- Goal: preserve the rationale behind decisions so teams don't relitigate or
  misunderstand them later.

## What it contributes to the thesis

ADRs are the **provenance and starting point** for this wiki. They prove the value of
externalizing decision rationale — but they stop at the specific instance. The thesis
extends the ADR by attaching a reusable [[holding]] and applying it under
[[stare-decisis]]. Critiquing exactly where the ADR stops is a core
[[open-questions|open question]].

## Pages it touched

- [[architectural-decision-record]] · [[decision-record]] · [[holding]] ·
  [[precedent]] · [[stare-decisis]] · [[michael-nygard]]
