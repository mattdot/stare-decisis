---
title: Overruling
tags:
  - concept
---

## Definition

**Overruling** is retiring or amending a [[holding]] because the rule itself is now
considered wrong, outdated, or superseded. Unlike [[distinguishing]] (which leaves the
holding intact and merely declines to apply it), overruling changes the rule for all
future cases.

## Why it matters

A reasoning system that cannot change its rules calcifies. Overruling is how holdings
evolve. The hard part is **propagation**: when a holding is overruled, every decision
and agent that depended on it needs to learn about the change.

Overruling must be *informed*, too. [[holbreich-adr-method-2025|Holbreich (2025)]] revives
[[michael-nygard|Nygard's]] warning against **blindly changing** a decision "without
understanding its motivation or consequences" — which "could mean damaging the project's
overall value without realizing it." A recorded [[holding]] is what makes a *considered*
overruling possible: you can only judge that a rule is wrong now if its original rationale is
in front of you. Blind reversal is the failure mode overruling-with-a-record prevents.

## In practice

- Record *why* the holding was overruled and *what replaces it*.
- Treat the change as a new [[decision-record]] in its own right.
- Knowledge is superseded, not deleted — keep the history so prior decisions remain interpretable.

## Relationships

- The counterpart to [[distinguishing]] within [[stare-decisis]].
- Acts on a [[holding]] and, through it, downstream [[precedent|precedents]].

## Open questions

- How does an overruling propagate to agents that cached the old holding?
- Who has authority to overrule — and does it differ for [[binding-vs-persuasive-precedent|binding vs. persuasive]] holdings?

## Sources

- [[lii-stare-decisis]] — precedent is "not an inexorable command."
- [[legalclarity-stare-decisis]] — the *Janus* five-factor test for overturning precedent.
- [[zimmermann-adm-fallacies-2025]] — review due dates; re-run old evaluations before reuse.
- [[holbreich-adr-method-2025]] — Nygard's "blind change" is overruling without the rationale.
