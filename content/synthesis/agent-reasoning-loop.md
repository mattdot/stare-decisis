---
title: The agent reasoning loop
tags:
  - synthesis
---

## What this is

The decision policy an agent follows when operating under [[stare-decisis|stare
decisis]]: retrieve and apply existing [[holding|holdings]] before reasoning from
scratch. This is the operational core of the thesis for agents.

## The loop

1. **Parse the current context.** Build a structured description of the situation.
2. **Retrieve relevant [[decision-record|decision records]].** From the wiki / store — or,
   for the highest-value holdings, preloaded into `AGENTS.md` so they are in context by
   default rather than conditional on a successful search. `AGENTS.md` usually also carries the
   org's codified **policies and standards**, so the agent reasons over both layers — standing
   rules *and* retrieved precedent — not decision records alone. See [[holding-activation]] and
   [[policy-vs-directive]].
3. **Extract their [[holding|holdings]].**
4. **Evaluate applicability conditions** via [[context-matching]].
5. **Apply matching holdings autonomously.** When a ratified holding fits, the agent
   [[following|follows]] it and **cites** it — no human gate, because applying already-ratified
   precedent is exactly what the agent is trusted to do. A routine following needs only a
   citation, not a new record.
6. **When no holding fits — or one must be set aside or retired — propose, don't rule.**
   Deriving a new decision, [[distinguishing|distinguishing]] a holding with a recorded
   carve-out, or [[overruling|overruling]] a stale one all *mint or change precedent*, so the
   agent produces a **proposal** and routes it to human ratification
   ([[escalation-and-oversight]]) instead of writing it into force. The proposal may be
   drafted by the agent, a human, or both; it carries no authority until reviewers approve it
   — at which point it is [[binding-vs-persuasive-precedent|binding]] rather than merely
   persuasive. Generating that draft from context is itself an open capability
   ([[dhar-can-llms-generate-add-2024]]); on a novel, consequential miss the agent should
   **prompt to record it** ([[coverage-gap-prompt]]).

## What it buys

- **Consistency** — the same context resolves the same way across sessions and repos.
- **Less repeated reasoning** — settled questions stay settled.
- **Fewer arbitrary/hallucinated choices** — judgment is anchored to precedent.
- **Anchoring in validated patterns** — an explicit holding starts the agent from a rule
  the organization already vetted, not from a blank page; departures are explicit and
  reviewable rather than silent.
- **Extending judgment to new questions** — because a holding is a *principle*, a review
  agent can apply it to a situation no one has decided yet, rather than re-reasoning from
  zero. See [[validating-holdings-with-agents]].
- **Scalability** — the body of precedent compounds, like an [[karpathy-llm-wiki|LLM wiki]].

## Failure modes to design against

- **Over-application** — firing a holding in a context it does not fit (a missed
  [[distinguishing|distinguish]]). Mitigated by stronger [[context-matching]] and
  [[holding-quality]].
- **Stale holdings** — applying a rule that should have been [[overruling|overruled]].
- **Conflict** — multiple holdings apply and disagree. See [[open-questions]] and
  [[binding-vs-persuasive-precedent]].
- **Prompt injection via sources** — see the guardrails in `AGENTS.md`.

## Relationships

- Implements [[stare-decisis]] over [[holding|holdings as primitives]].
- Its retrieval step is supplied by [[holding-activation]] (preload vs. search).
- Consumes the [[holding-schema]] representation.

## Sources

- [[karpathy-llm-wiki]]
- [[dhar-can-llms-generate-add-2024]] — LLMs generating the decision of an ADR from context.
- [[scale-prbench-legal-2025]] — frontier models reach answers via opaque reasoning paths.
- [[han-courtreasoner-2025]] — invalid arguments and irrelevant citations in judicial reasoning.
- [[reasoning-quality-trend]] — how fast reasoning is improving, and the auditability gap.
