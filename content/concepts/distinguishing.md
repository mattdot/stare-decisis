---
title: Distinguishing
tags:
  - concept
---

## Definition

**Distinguishing** is the act of justifying why an otherwise-relevant [[holding]] does
*not* apply to the case at hand, because the current context differs in a way that
matters. Borrowed from legal reasoning, where a court distinguishes a precedent to
avoid following it without overturning it.

## Why it matters

Distinguishing is the pressure valve that keeps [[stare-decisis|stare decisis]] from
becoming blind rule-following. It lets a decider depart from a precedent *narrowly and
explicitly* — the holding survives intact; it simply does not reach this case.

This is distinct from [[overruling]]: distinguishing says "the rule is fine, it just
doesn't fit here"; overruling says "the rule itself should change".

## Example

Two dependency holdings that look contradictory until you distinguish them:

- **Holding A:** When a dependency is needed for a single trivial function under ~30
  lines, prefer vendoring or reimplementing over adding the package — the supply-chain
  and upgrade cost outweighs the reuse.
- **Holding B:** For libraries that touch auth, crypto, or serialization, prefer a
  well-maintained third-party package over an in-house version — the security surface
  dominates.

Facing "should we pull in a small JWT-signing library?", Holding A seems to say *reimplement*
(it's small). But the decider **distinguishes** A: this code touches crypto, so the
condition that makes A apply (trivial, low-stakes) does not hold — Holding B governs
instead. A is not overruled; it simply does not reach this case. The two rules coexist
because their conditions partition the space, and distinguishing is how an agent picks the
right one.
## Relationships

- A controlled exception within [[stare-decisis]].
- The narrowing counterpart to [[following]] (applying a holding unchanged); both cite the
  prior holding, but distinguishing limits its reach.
- Depends on [[context-matching]] — distinguishing is the negative result of a match.
- Contrast with [[overruling]].

## Open questions

- What level of contextual difference is enough to distinguish, versus a stretch to
  avoid an inconvenient holding?
- For agents: how is a distinguishing justification recorded and audited?

## Sources

- [[legalclarity-precedent-types]] — distinguishing is "where much of the real lawyering happens."
- [[legalclarity-stare-decisis]] — distinguishing as the middle path between following and overruling.
- [[lii-precedent]] — precedent applies only when facts and issues match.
