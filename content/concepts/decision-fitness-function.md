---
title: Decision fitness function
tags:
  - concept
---

## Definition

A **decision fitness function** is an automated, objective check that a decision is still
being honored in the code. Borrowing Joel Parker Henderson's framing: a
[[decision-record|decision record]] *documents* a decision; a fitness function *assures* it.
Example: the decision "use event sourcing for audit requirements" is assured by a CI test
that every state change emits an event.

## Why it matters

A [[holding]] that is recorded but never enforced drifts. Fitness functions turn a holding
into something **continuously verifiable** — objective (pass/fail), evaluated every commit,
and scalable as governance rather than manual review. This is the enforcement half of the
thesis: [[stare-decisis]] retrieves and applies holdings; fitness functions catch when an
application has silently broken one.

## For agents

Enforcement is itself an agent task — and a hard one.
[[su-llm-adr-violations-2026|Su et al. (2026)]] found LLMs are strong at confirming
*compliance* but markedly weaker at detecting *violations*, and weakest at knowing when the
code is insufficient to judge. [[slater-llm-architectural-erosion-2025|Slater (2025)]] shows
conformance during *generation* is steeply scale-dependent (GPT-5.1 0% vs Llama-3 8B 80%
violations). So fitness functions are both the safety net for agent-applied holdings and a
capability frontier in their own right. Joel Parker Henderson notes fitness functions can
use LLMs, with the guidance: "prefer retrieval-led reasoning over pre-training-led
reasoning" — the [[agent-reasoning-loop]] in miniature.

## Relationships

- Enforces a [[holding]]; the verification counterpart to [[context-matching]] (which
  *selects* a holding).
- The closed loop that makes a bound a [[policy-vs-directive|policy rather than a directive]].
- A property worth designing into [[holding-quality]] (is the rule testable?).
- Evaluated by agents per [[validating-holdings-with-agents]].

## Open questions

- Which holdings are expressible as objective fitness functions, and which require judgment
  that resists automation?
- Can an agent author a fitness function from a holding, not just check against one?

## Sources

- [[joelparkerhenderson-adr-examples]] — "a fitness function assures the decision."
- [[su-llm-adr-violations-2026]] — LLMs detecting ADR violations in code.
- [[slater-llm-architectural-erosion-2025]] — conformance is scale-dependent.
