---
title: Policy vs. directive
tags:
  - concept
---

## Definition

A **directive** bounds a single output: "use cursor pagination on `/orders`." A **policy**
bounds the decision procedure: "when an endpoint returns an unbounded collection, require
cursor pagination, because retrofitting it is a breaking change." A directive is an
imperative command aimed at one case; a policy is a conditional, tradeoff-bearing rule that
governs every case its conditions reach. A [[holding]] is a policy in this sense, and the
distinction is what lets the same rule carry to `/orders`, `/events`, and the endpoint no
one has built yet.

## Why it matters

As agents become autonomous deciders, bounding their output increasingly has to be **policy,
not directives**. When a human reviews every action, directives suffice: you correct each
output as it appears. Once an agent acts without a human in the loop on each decision, you
cannot pre-write a directive per action, and the only thing that scales is standing policy
the agent applies itself. Autonomy is what turns "a rule would be nice" into "a policy is
required." This is the same shift the thesis argues from the knowledge side, seen from the
control side: a [[decision-record|decision record]] that carries a holding *is* a policy an
agent can inherit, rather than a directive a human must keep issuing.

The forms behave differently as they accumulate:

- **Directives don't compose.** A pile of one-off commands can silently conflict, and
  nothing in a directive says when it stops applying. A policy carries its conditions, so a
  later case can [[distinguishing|distinguish]] it (the conditions don't fit here) or
  [[overruling|overrule]] it (the rule is wrong now) — disciplined moves a bare directive
  doesn't support.
- **Policy is the closed-loop form.** A directive is open-loop: issue the command, hope it
  was right. A policy can be checked against the action after the fact — assert the rule,
  let the agent act, then verify the action against the rule. That verification is the
  [[decision-fitness-function|fitness function]] and the review-agent compliance check; it
  is what makes governing agent output a control loop rather than a stream of corrections.

## A graded hierarchy, not a binary

Governance practice splits "the rules" into more than two tiers.
[[michalsons-policy-hierarchy-2025|Michalsons (2025)]] sorts internal documents by
enforcement level: **policy → procedure → standard → guideline**. A *policy* is a mandatory
statement of principle tied to strategy; a *procedure* is the mandatory steps to comply with
it; a *standard* is a uniform configuration the policy points to; a *guideline* is voluntary
advice. That maps cleanly onto this wiki: a **policy is a [[holding]]**, a **procedure is the
implementation of [[following]]** it, a **standard is a [[decision-fitness-function]]**, and a
**guideline is [[holding-vs-dicta|dicta]]** — informative but not binding. The directive in
the binary above is none of these: it is a one-off instruction below the policy line.

The hierarchy also names the internal anatomy of a holding. Lewis Eisen's split (via
Michalsons) of a *policy decision* (what the body adopts) → *policy statement* (the written
rule) → *policy instrument* (the document carrying it) is the same shape as this wiki's
decision → holding → [[decision-record]]. The mandatory/voluntary axis is itself the
[[binding-vs-persuasive-precedent|binding vs. persuasive]] distinction.

## Relationships

- A [[holding]] is a policy, not a directive; this is the control-side reading of why a
  holding must be conditional and generalizable rather than a restated instruction.
- The policy form is what makes a holding a [[machine-usable-reasoning-primitive]]: a rule
  an agent applies, not a command it merely echoes.
- Policy is enforced as a closed loop by the [[decision-fitness-function]] and checked by
  agents under [[validating-holdings-with-agents]].
- The enforcement hierarchy (policy/procedure/standard/guideline) maps onto
  [[holding]], [[following]], [[decision-fitness-function]], and [[holding-vs-dicta]];
  its mandatory/voluntary axis is [[binding-vs-persuasive-precedent]].
- The shift from directive to policy is driven by the autonomy force on the
  [[index|homepage]] and reused in the [[agent-reasoning-loop]].

## Open questions

- Where is the boundary? Some constraints (secrets, destructive actions) may genuinely
  warrant hard directives rather than conditional policy. Which bounds should never be
  distinguishable? (The control-side twin of this is in [[escalation-and-oversight]]: which
  decisions must always route to a human.)
- Does expressing a bound as policy rather than a directive measurably change agent
  behavior, or only the reviewability of it after the fact?

## Sources

- [[michalsons-policy-hierarchy-2025]] — the policy/procedure/standard/guideline enforcement hierarchy.
- [[joelparkerhenderson-adr-examples]] — fitness functions assure a decision, the closed-loop counterpart to a directive.
- [[su-llm-adr-violations-2026]] — checking an action against a policy is itself a hard agent task.
