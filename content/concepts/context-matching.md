---
title: Context matching
tags:
  - concept
---

## Definition

**Context matching** is the act of deciding whether a new situation is "sufficiently
similar" to a prior case for that case's [[holding]] to apply. It is the operation at
the heart of [[stare-decisis|stare decisis]].

## Why it matters

Everything downstream depends on this judgment. Match too loosely and holdings fire in
the wrong contexts; match too strictly and the system never reuses anything. For agents
this must be precise enough to execute — which raises the question of *representation*.

## Approaches (to evaluate)

- **Structured conditions** — holdings declare explicit applicability predicates that
  are checked against a structured description of the context.
- **Semantic retrieval** — embedding-based similarity surfaces candidate holdings.
- **Hybrid** — retrieve semantically, then confirm against structured conditions.

## Relationships

- The mechanism [[stare-decisis]] relies on.
- A negative match result is [[distinguishing]].
- Feasibility depends on [[holding-quality]] (conditions must be explicit) and on the
  [[holding-schema]] representation.

## Open questions

- How is "sufficiently similar" defined precisely enough for an agent to act on?
- Where is the line between a true match and a [[distinguishing|distinguishable]] case?

## Sources

- [[karpathy-llm-wiki]] — on retrieval vs. precompiled knowledge.
