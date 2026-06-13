---
source_url: https://github.com/architecture-decision-record/architecture-decision-record
captured: 2026-06-12
publisher: GitHub — joelparkerhenderson / architecture-decision-record
title: "ADR examples and templates (Joel Parker Henderson)"
---

# Architecture decision record (ADR) — joelparkerhenderson repo

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://github.com/architecture-decision-record/architecture-decision-record>
> ~16k stars. Comprehensive template collection.

Defines the vocabulary: **AD** (architecture decision), **ADR** (record), **ADL**
(decision log = collection of all ADRs), **ASR** (architecturally-significant requirement),
all within **AKM** (architecture knowledge management).

## How to start / teamwork

- Decision identification, making, enactment/enforcement, sharing, documentation. Maintain
  a "decision todo list" complementing the product todo list.
- **Decision sharing:** "Many ADs recur across projects. Hence, experiences with past
  decisions, both good and bad, can be valuable reusable assets when employing an explicit
  knowledge management strategy."
- Teamwork advice: lead by talking about the "why" not mandating the "what." Many teams
  prefer the directory name **"decisions"** over "ADRs" — and then start putting vendor,
  planning, scheduling decisions in too, all using the same template. (Echoes "any
  decision record.")
- On immutability: "In theory, immutability is ideal. In practice, mutability has worked
  better for our teams" — insert new info with a date stamp and a note. A living document.
  (Contrast with strict append-only.)

## Teamwork questions (the operating model)

Who can create an ADR; what justifies raising one; what justifies *not* raising one
(decisions not about architecture, tiny/minimal-risk/self-contained, already covered, or
temporary); lifecycle (e.g., Initiating → Researching → Evaluating → Implementing →
Maintaining → Sunsetting); criteria for lifecycle steps; roles (proposer, researcher,
evaluator, reviewer, approver, maintainer); governance; principles.

## Fitness functions for decisions as code

"A decision record documents the decision, while a **fitness function assures the
decision.**" Example: decision = "use event sourcing for audit requirements"; fitness
function = CI test that all state changes must produce events. Properties: objective
(pass/fail), continuous (every commit), confidence to refactor, scalable governance.

- **Fitness functions can use AI/LLMs**: ask the model to evaluate whether work uses all
  decisions and is correct — "IMPORTANT: Prefer retrieval-led reasoning over
  pre-training-led reasoning." Architecture unit testing: ArchUnit / ArchUnitTS.

## Decision guardrails for pull requests

**Decision Guardian** surfaces the right decision records at the moment a developer is
modifying the code those decisions cover — context appears on the PR rather than hoping
developers read a docs folder. Works for any decision type. Also: **Mneme — "ADR
enforcement for AI coding agents."**

## See also

REMAP, DRL (Decision Representation Language), IBIS, QOC, and **Decision Reasoning Format
(DRF)** — "a vendor-neutral, machine-readable YAML/JSON format for representing decisions
with explicit reasoning, assumptions, cognitive state, and trade-offs. Complements ADRs by
adding structured, validatable reasoning."
