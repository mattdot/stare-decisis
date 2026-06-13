---
title: Decision triage
tags:
  - concept
---

## Definition

**Decision triage** is the judgment of which decisions are worth capturing in a
[[decision-record]] at all — and, for this wiki, which are worth promoting into a reusable
[[holding]]. Widening records to cover [[decision-record|any decision type]] makes triage
essential: without it, the body of precedent fills with noise.

## Why it matters

The thesis depends on a body of precedent that is both **broad** (many decision types)
and **trustworthy** (not cluttered with trivia). Triage is the discipline that keeps the
second from undermining the first. It also marks where a decision is *settled* enough to
record, and where a recorded decision is *general* enough to yield a holding.

## The architectural significance test

[[zimmermann-any-decision-records-2021|Zimmermann (2021)]] offers a quick seven-criterion
test for whether a decision is architecturally significant. Read more generally, it is a
**triage rubric** for "is this worth capturing?":

1. Impact on business value and risk?
2. Key stakeholder concern?
3. Unusual quality-of-service requirement (an order of magnitude beyond previous)?
4. About external dependencies that are uncontrollable, unpredictable, or unreliable?
5. Cross-cutting, system-wide impact?
6. First-of-a-kind character (novelty for the team)?
7. Caused bad experience and trouble in the past?

Significance is a **spectrum**, not a binary: a decision can be worth recording without
being architectural, and worth a holding without being either.

## Relationships

- Gates what enters a [[decision-record]].
- Counterbalanced by [[precedent-coverage]]: triage is a *worth* filter, not a volume cap.
  Under-recording starves coverage; over-recording adds noise.
- Feeds [[holding-quality]]: triage decides *whether* to extract a rule; holding quality
  decides *whether the rule is any good*.
- Complements [[context-matching]] — triage is about capture-time worth; context matching
  is about apply-time relevance.
- A consequence tier also feeds [[escalation-and-oversight]]: high stakes can route a
  decision to a human regardless of confidence.

## Open questions

- Is the same rubric right for promoting a decision into a [[holding]], or does that need
  stricter criteria?
- Can an agent apply a triage rubric consistently, or is capture-worth inherently a human call?

## Sources

- [[zimmermann-any-decision-records-2021]]
