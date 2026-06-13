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
   default rather than conditional on a successful search. See [[holding-activation]].
3. **Extract their [[holding|holdings]].**
4. **Evaluate applicability conditions** via [[context-matching]].
5. **Apply matching holdings** — [[following]] them — and **record the citation** so the new
   decision links back to the holdings it relied on (or narrowed via [[distinguishing]]).
6. **Derive a new decision only when** no holding applies, or an existing holding must
   be [[overruling|overruled]]. This authoring step — generating a decision from its
   context — is itself an open capability: see [[dhar-can-llms-generate-add-2024]]. When the
   miss is on a novel, consequential question, the agent should also **prompt to record it**
   — turning the gap into a new decision record. See [[coverage-gap-prompt]].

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
