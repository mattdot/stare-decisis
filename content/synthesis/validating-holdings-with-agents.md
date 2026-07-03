---
title: Validating holdings with agents
tags:
  - synthesis
---

## What this is

The thesis has two halves. **Application** — an agent retrieves a [[holding]] and applies it
(the [[agent-reasoning-loop]]). **Validation** — checking that code actually honors the
holdings that govern it. This page tracks the validation half: can an agent reliably tell
when a holding is being followed, broken, or simply not answerable from the available code?

## What the evidence says

- **Compliance is easy; violations are hard; "can't tell" is hardest.**
  [[su-llm-adr-violations-2026|Su et al. (2026)]] checked code against 980 ADRs: ~91%
  accuracy overall, but accuracy fell in the order Compliant → Not Compliant →
  Code-Insufficient. Confirming a rule is honored is far easier than catching a violation,
  and hardest of all is recognizing the rule can't be judged from code at all.
- **The hard cases are about missing context, not weak reasoning.** 28% of Su's errors were
  "can't infer implicit/missing context"; the worst ADR types were deployment/infrastructure
  (42%) and principle/intent (26%) — decisions whose deciding evidence lives outside the
  code. This is the same grounding ceiling seen in the [[reasoning-quality-trend]].
- **Conformance during generation is scale-dependent.**
  [[slater-llm-architectural-erosion-2025|Slater (2025)]]: GPT-5.1 produced 0% architectural
  violations, Llama-3 8B produced 80%. [[vo-slm-reasoning-depth-2026|Vo et al. (2026)]]: a
  reasoning gap appears around 3B parameters. The agent doing the validating must clear a
  capability threshold.
- **Plausible-but-wrong is the danger.** [[jsanca-engineering-failure-records|Jsanca]] and
  [[zimmermann-adm-fallacies-2025|Zimmermann]] document
  [[ai-architectural-overconfidence|overconfident]] output that compiles and looks elegant
  while violating the architecture.

## The implication

Validation should be framed as a [[decision-fitness-function]]: objective, continuous,
automated where possible, with the LLM as a "second reader" rather than the sole judge.
Holdings that can be expressed as testable conditions are the ones an agent can police
today; holdings that depend on context absent from the code need human-in-the-loop review or
richer holding records that carry that context.

## Validating the holding itself, not just the code

The checks above validate *compliance* — does the code honor the holding? A prior question is
whether the holding was *sound when minted*, which is where the wiki's limit on
**ratified-but-not-neutral authority** bites: a holding's force comes from reviewers approving
it, but those reviewers are no neutral arbiter, there is no adversarial argument, and there is
no appeal (see [[decision-record]], [[open-questions]]).
[[holbreich-adr-method-2025|Holbreich's]] account of Harmel-Law's **Advice Process** is a
*partial* mitigation. Before deciding, the decider must consult everyone affected and those
with expertise — deliberately including people who will **disagree** — and must record their
advice, though no consensus is required and no one holds a veto. That reintroduces structured,
non-binding adversarial input: the closest engineering analogue to adversarial argument, and a
candidate protocol for how an autonomous agent should gather and record dissenting input
before minting a new holding. It narrows the authority gap; it does not close it — there is
still no neutral judge and no appellate check.

## Relationships

- The validation counterpart to the [[agent-reasoning-loop]].
- Operationalized as a [[decision-fitness-function]]; guards against
  [[ai-architectural-overconfidence]].
- Where the check is uncertain, the case is routed to a human via
  [[escalation-and-oversight]]; automation bias is the risk on that handoff.
- Shares the grounding ceiling described in [[reasoning-quality-trend]].
- Raises a [[holding-quality]] question: should holdings carry their own checkable
  conditions?

## Sources

- [[su-llm-adr-violations-2026]] · [[slater-llm-architectural-erosion-2025]] ·
  [[vo-slm-reasoning-depth-2026]] · [[jsanca-engineering-failure-records]] ·
  [[zimmermann-adm-fallacies-2025]] · [[joelparkerhenderson-adr-examples]] ·
  [[holbreich-adr-method-2025]]
