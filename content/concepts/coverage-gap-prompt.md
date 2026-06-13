---
title: Coverage-gap prompting
tags:
  - concept
---

## Definition

**Coverage-gap prompting** turns a retrieval miss into a recording opportunity. When an
agent works a decision and finds **no applicable [[holding]]** — an empty retrieval against
a genuinely novel question — that emptiness is itself a signal: the decision space is
uncovered here. Rather than silently reasoning from scratch and moving on, the agent
**flags the gap and prompts** the user to capture a [[decision-record]] (and, if the
decision settles a new question, a [[holding]]).

This converts the silent-failure mode named in [[holding-activation]] into a visible,
actionable event. A missed holding normally fails open and invisibly; coverage-gap
prompting makes "nothing matched" *announce itself*.

## Why it matters

[[precedent-coverage]] says consistency is built by recording more decisions, but recording
is the step teams skip. Coverage-gap prompting makes the system **self-extending**: every
novel decision the agent encounters becomes a candidate entry, surfaced exactly when the
context is freshest — at the moment the decision is being made. Gaps stop being permanent
holes and become a **recording backlog** the agent helps generate.

The discipline is light by design: the agent *suggests*, it does not auto-author. A human
(or a higher-bar review step) still decides whether the decision clears
[[decision-triage|triage]] and is worth a durable rule. This keeps the
[[precedent-coverage|coverage vs. noise]] balance intact — the prompt widens coverage,
triage keeps it signal.

## When to fire

Not every empty retrieval deserves a prompt; that would reintroduce noise. The signal is
strongest when:

- The decision is **novel** (no near-match holding, not merely a phrasing mismatch — a
  [[context-matching]] judgment).
- The decision is **consequential** enough to clear [[decision-triage]].
- The same gap is **hit repeatedly** — recurrence is strong evidence the space is worth
  covering.

A weak or one-off gap can be noted without interrupting; a strong or recurring one warrants
an active prompt.

## Relationships

- Operationalizes [[precedent-coverage]] — gaps become a recording backlog.
- Makes the silent-failure surface of [[holding-activation]] visible.
- Fires at step 6 of the [[agent-reasoning-loop]] (no holding applies → author one).
- Gated by [[decision-triage]] (prompt-worth) and [[context-matching]] (is it really novel?).
- An empty retrieval is also an [[escalation-and-oversight|escalation]] trigger: route the
  novel decision to a human, and capture what they decide.

## Open questions

- What threshold separates "prompt now" from "log quietly" — novelty score, consequence,
  recurrence count, or a blend?
- Should repeated empty retrievals for the *same* context auto-escalate from a quiet note
  to an active prompt?
- Can the agent draft the candidate decision record from the reasoning it just did, leaving
  the human only to approve and refine?

## Sources

- [[dhar-can-llms-generate-add-2024]] — an agent can draft the decision from context, which
  is what a coverage-gap prompt would offer the human to approve.
- [[su-llm-adr-violations-2026]] — detecting the *absence* of a governing rule is the
  "can't tell" case, the hardest for agents; recurrence helps disambiguate.
