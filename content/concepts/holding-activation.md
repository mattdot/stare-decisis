---
title: Holding activation
tags:
  - concept
---

## Definition

**Holding activation** is the step that puts a [[holding]] *into force* for agents: making
it present at the moment an agent writes code or reviews a change, rather than leaving it
filed in a record the agent may never retrieve. In common law a holding becomes binding
automatically by the deciding court's position in the hierarchy; an agent has no such
ambient authority structure, so the holding has to be **placed where the agent will read
it**.

The practiced mechanism is the repository's `AGENTS.md`: the holdings — or links to the
[[decision-record|records]] that carry them — are written into the always-loaded
instructions. That file is usually **already** home to the organization's codified rules —
policies, engineering standards, platform conventions — so activating a holding places it
*alongside* them. The agent then reads both layers at once and is not reasoning from decision
records alone: it has the standing [[policy-vs-directive|policies and standards]] and the
retrieved precedent in the same context. Two complementary uses follow:

- **Authoring.** A coding agent sees the relevant holdings in context and writes artifacts
  that conform to them from the start.
- **Enforcement.** A review agent applies the same holdings as acceptance criteria —
  the [[decision-fitness-function]] in action. See [[validating-holdings-with-agents]].

Scoped instructions sharpen this: special rules that apply **only when editing or reviewing
a [[decision-record]]** (for example, "a decision that settles a new question must emit a
holding section; a decision that relies on a prior holding must cite it"). The instructions
govern the records; the records carry the holdings; `AGENTS.md` keeps both in front of the
agent.

## Where the holding lives

A holding does not need a separate store. It can simply be **an additional section in the
deciding decision record** — authored by the decider, at decision time, alongside the
context and rationale. This answers the record format's standing
[[decision-record|open question]] ("first-class field, or derived on demand?") in favor of
*first-class but in-place*: the rule travels with the case that made it.

## Why it matters

Activation is the missing half of the [[agent-reasoning-loop]]. The loop's retrieval step
assumes the agent *finds* the relevant holding — but a holding that is never retrieved
silently fails open: the agent reverts to reasoning from scratch and the consistency
guarantee lapses without any visible signal. A **distinguished** holding is reviewable; a
**missed** holding is invisible. Loading holdings into `AGENTS.md` collapses that retrieval
risk for the holdings that matter most — they are in context by default, not conditional on
a successful search.

The limit is budget: only so many holdings fit in always-loaded instructions, so activation
forces the same [[decision-triage]] discipline that governs which decisions become holdings
at all. Links let the rest stay one hop away.

## Relationships

- Activates a [[holding]] so it is applied under [[stare-decisis]].
- Supplies the retrieval step of the [[agent-reasoning-loop]] (preload vs. search).
- Is how a [[decision-fitness-function]] reaches the review agent.
- Bounded by [[decision-triage]] — instruction budget is finite.
- Its silent-failure gaps are the [[precedent-coverage]] problem seen at apply time.
- The scoped instructions govern edits to a [[decision-record]].

## Open questions

- What belongs *inline* in `AGENTS.md` versus *linked* — by authority, by recency, by how
  often the holding is hit?
- When a holding is [[overruling|overruled]], what keeps `AGENTS.md` from pointing at a
  retired rule? (The propagation problem, now with a concrete surface.)
- Does preloading holdings bias the agent toward over-application — firing a rule because it
  is in context rather than because it fits? See [[context-matching]].
- When activation finds *nothing*, that empty retrieval is itself a signal — see
  [[coverage-gap-prompt]].

## Sources

- [[karpathy-llm-wiki]] — `AGENTS.md` / instructions as the always-loaded substrate an agent reads.
- [[joelparkerhenderson-adr-examples]] — fitness functions as decision enforcement.
- [[su-llm-adr-violations-2026]] — agents enforcing recorded decisions: compliance easy, violations hard.
