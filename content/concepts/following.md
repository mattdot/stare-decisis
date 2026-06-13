---
title: Following
tags:
  - concept
---

## Definition

**Following** is applying a prior [[holding]] to a new decision because the context
matches. It is the ordinary, positive act of [[stare-decisis|stare decisis]] — the case
where the precedent simply governs — and the complement to [[distinguishing]] (setting a
holding aside) and [[overruling]] (changing it). Together these are the three things a
decider can do with an applicable precedent: **follow it, distinguish it, or overrule it.**

## Decisions are not made in isolation

A new decision should **cite the prior decisions it relied on.** Citation is not optional
bookkeeping — it is what turns a pile of records into a connected body of precedent, and
it makes an agent's reasoning auditable: you can see *which* holdings produced a decision,
not just the decision. Two cases both demand a citation:

- **Following** — the new decision relies on an existing holding without changing it.
  ("Per [[holding|HOLDING-014]], we used a log-based streaming platform.") The holding is
  reaffirmed and its authority compounds.
- **Narrowing** — the new decision applies a holding but limits its reach, via
  [[distinguishing]]. ("HOLDING-014 applies, but not to sub-second-latency systems; here
  we chose otherwise.") The holding survives, with a sharper boundary.

Both link the new record back to the holding. The difference is only whether the holding's
scope changes.

## Not every decision record establishes a new holding

This is the key correction to a naïve reading of the thesis. A [[decision-record]] can be
one of two kinds:

- **Holding-creating** — it settles a question for the first time and emits a reusable rule.
- **Holding-applying** — it *uses* one or more existing holdings and creates no new rule;
  its value is the citation trail and the local outcome.

Most decisions, like most court cases, are the second kind. Forcing every record to mint a
new holding would flood the precedent base with weak, redundant rules — the opposite of
[[holding-quality]]. [[decision-triage]] decides not only whether to record a decision, but
whether it actually warrants a *new* holding or merely *cites* existing ones.

## Citation can be lighter than a record

Following does not always justify a [[decision-record]] at all. The weight of the citation
should match the weight of the decision:

- **Routine application — cite in the code.** When applying a holding is the obvious,
  conventional move — adding another paginated endpoint under a pagination holding — minting
  a record adds noise, not signal. The agent implements per the holding and cites it where
  the next reader will be: a code comment (`// per HOLDING-014: cursor pagination required`).
  No record is created. This is the most common form of following, and it keeps the
  precedent base free of trivia ([[decision-triage]]).
- **Substantive application — cite in a record.** When the decision is worth recording in
  its own right — it weighs real options, has local consequences, or others will need its
  rationale — the new record cites the holding it followed.
- **Departure — always a record.** [[distinguishing|Distinguishing]] or [[overruling]] a
  holding is never routine. Setting a rule aside or changing it must be written down so the
  next decider sees the carve-out. This is the asymmetry: *following* a holding can be as
  light as a code comment, but *departing* from one always earns a record.

## Why it matters

Following is the common case the [[agent-reasoning-loop]] is built around: retrieve a
holding, confirm it fits, apply it, and **record the citation**. Most of an agent's
decisions should be holding-applying, anchored to vetted rules — which is exactly the
[[holding|anchoring]] benefit the thesis claims. New holdings
should be the exception, authored deliberately when no precedent fits.

Following must also be *informed*. [[holbreich-adr-method-2025|Holbreich (2025)]] revives
[[michael-nygard|Nygard's]] founding warning: a decider who doesn't understand a past
decision can only **blindly accept** it (apply it without grasping its rationale) or blindly
reverse it. Blind following is the failure a cited [[holding]] exists to prevent — the
citation carries the *why*, so the next decider (or agent) applies the rule understanding
when it holds, not by rote.

## Relationships

- The positive complement to [[distinguishing]] and [[overruling]] within [[stare-decisis]].
- Applies a [[holding]]; selection is via [[context-matching]].
- Produces a citation edge that the [[holding-schema]] should represent.
- Whether a record creates or merely applies a holding is a [[decision-triage]] question.

## Open questions

- Should the citation graph (which decisions cite which holdings) be first-class in the
  [[holding-schema]], so an [[overruling]] can propagate to every decision that followed it?
- How does an agent decide it is *following* vs. *distinguishing* at the boundary — when the
  fit is partial?
- Where is the threshold between a code-comment citation and a record-worthy following, and
  can an agent apply it consistently? A code-comment citation is invisible to the citation
  graph above — does propagating an [[overruling]] then require scanning code, not just
  records?

## Sources

- [[legalclarity-precedent-types]] — binding precedent a later court must follow.
- [[lii-precedent]] — precedent applies when facts and issues match.
- [[konishi-adr-operations]] — "we already decided this, here is why, link" — citation in practice.
- [[holbreich-adr-method-2025]] — Nygard's "blind acceptance" is following without the rationale.
