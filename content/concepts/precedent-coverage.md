---
title: Precedent coverage
tags:
  - concept
---

## Definition

**Precedent coverage** is how much of the decision space is actually backed by a recorded
[[holding]]. Consistency under [[stare-decisis]] only holds *where a holding exists to be
applied*. Everywhere the body of precedent is silent, an agent has nothing to retrieve and
falls back to reasoning from scratch — so coverage, not just quality, sets the ceiling on
how consistent the system can be.

The corollary is direct: **consistency is built by recording more decisions.** Each
recorded decision that yields a holding fills in part of an otherwise sparse space; each
unrecorded decision is a missed chance to make the next similar decision resolve the same
way. Under-recording does not fail loudly — it leaves gaps that look exactly like normal
free reasoning (see the silent-failure problem in [[holding-activation]]).

## Why it matters

This reframes the cost of *not* writing a decision down. The usual objection to recording
more is overhead; the hidden cost is a permanently thinner precedent base. Where law gets
near-complete coverage for free — appellate decisions are published as a matter of course —
an engineering org records only a fraction of what it decides, so its precedent space is
sparse and selection-biased by default. The agent then free-reasons in the holes, and the
consistency the thesis promises silently lapses there.

So coverage is a first-class goal, not a byproduct. The more of the real decision space is
captured as holdings, the more often retrieval succeeds and the less often the agent
improvises.

## The tension with triage

This pulls against [[decision-triage]], which exists to keep the record from filling with
noise. The two are not in contradiction — they guard *different* failure directions:

- **Too little recording** → sparse coverage → silent free-reasoning in the gaps.
- **Too much recording** → noise → the precedent base becomes untrustworthy and unsearchable.

Triage is not a volume cap; it is a *worth* filter. The aim is to record everything that
carries reusable judgment and nothing that does not — which usually means recording **more**
than teams do today, just not indiscriminately. Coverage says "fill the space"; triage says
"with signal, not noise."

## Relationships

- Sets the ceiling on the consistency [[stare-decisis]] can deliver.
- Counterbalances [[decision-triage]] — worth filter, not volume cap.
- Its gaps are the silent-failure surface described in [[holding-activation]].
- Filled in practice by [[coverage-gap-prompt|coverage-gap prompting]] — empty retrievals
  become a recording backlog.
- Each unit of coverage is one recorded [[decision-record]] that yields a [[holding]].

## Open questions

- How do you *measure* coverage — by decision type, by code area, by how often retrieval
  comes back empty?
- Does an empty retrieval (the agent found no applicable holding) become a signal to
  **author** one, turning gaps into a recording backlog? Yes — see
  [[coverage-gap-prompt]].
- Where exactly is the line between worth-recording and noise, and can an agent hold it
  consistently? (The open question [[decision-triage]] already raises.)

## Sources

- [[zimmermann-any-decision-records-2021]] — widening records to any decision type expands the coverable space.
- [[lii-precedent]] — precedent only governs issues a prior case actually decided; unrecorded ground is uncovered.
- [[karpathy-llm-wiki]] — the body of knowledge compounds only as entries are added.
