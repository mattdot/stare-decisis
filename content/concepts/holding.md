---
title: Holding
tags:
  - concept
---

## Definition

A **holding** is a generalized decision rule derived from a specific decision, intended
to guide future decisions in similar contexts. Borrowed from law, where the holding is
the rule a case actually stands for — distinct from the surrounding narrative.

A holding is not the full reasoning. It is the **portable version of the reasoning** —
the part that travels to the next decision. The rest is commentary that should *not* be
applied as a rule — see [[holding-vs-dicta]].

## Why it matters

A [[decision-record|decision record]] without a holding records *what* was decided. A
holding records *how to decide* the next, similar case. That shift is what turns a
library of documentation into a reusable reasoning system. It is the unit that
[[stare-decisis|stare decisis]] operates on and that an [[agent-reasoning-loop|agent]]
retrieves and applies.

## Example

- **Decision:** Store monetary amounts as integer minor units (cents), not floats.
- **Holding:** When a value represents money, store it as an integer in the smallest
  currency unit; never use floating point — rounding error is silent and unrecoverable.

The decision is about one column in one system. The holding is about *every* place money
is stored, in any system. Note this is **not** architecture — holdings come out of any
recurring judgment (data modeling, APIs, dependencies, operations, process), not just
system design. See [[decision-record|any decision type]].

Write the holding as **evergreen** — a standing rule, not a dated event. The decision is
point-in-time ("on 2026-03-04 we switched the balance column to integer cents"); the
holding it yields should read true whenever it is consulted ("when a value represents
money…"). Keep dates, ticket numbers, and "now/recently" out of the rule itself; when it
stops being true, it is [[overruling|overruled]], not quietly rewritten. See
[[holding-quality]].

## Examples across decision types

Holdings are most convincing when they are *not* about architecture. Each pairs a
point-in-time **decision** with the evergreen **holding** it stands for:

| Decision type | Decision (point-in-time) | Holding (evergreen rule) |
| ------------- | ------------------------ | ------------------------ |
| **Data** | Store timestamps in UTC plus the source offset | When persisting a user-facing time, store UTC *and* the originating timezone separately — local intent cannot be reconstructed from UTC alone. |
| **API** | Add cursor pagination to the `/events` endpoint | When an endpoint returns a collection that can grow unbounded, require cursor-based pagination from v1 — retrofitting it is a breaking change. |
| **Operations** | Add an idempotency key to the payments retry | When a write operation may be retried, require it to be idempotent or guarded by an idempotency key — blind retries cause duplicate side effects. |
| **Security** | Allowlist the post-login redirect target | When a redirect target comes from user input, validate it against an allowlist — open redirect is the default failure mode. |
| **Process** | Require a failing test with the hotfix | When a bug reaches production, the fix must include a regression test that fails without it — otherwise the rule is unenforceable. |
| **Ways of working** | Ship the feature flag without a sign-off meeting | When a decision is reversible and low-blast-radius, prefer acting and recording over seeking consensus first — consensus cost exceeds the cost of being wrong. |

A *bad* holding restates a dated decision as if it were a rule — "we use Postgres." The
holding is the **portable reasoning** behind it: "when we need relational integrity plus
JSON flexibility at moderate scale, prefer Postgres over a document store." The first is a
fact about one system; the second guides the next decision.

## What makes a holding usable by an agent

A holding turns a decision into something an agent can actually reason with, because it is:

- **Structured** — a rule with explicit conditions, not a sentence of prose.
- **Conditional** — it states *when* it applies, so the agent can test the fit.
- **Generalizable** — it reaches a class of cases, not just the one already decided.

So instead of the bare fact —

> "We store money as cents"

— the agent gets a rule it can apply:

> "When a value represents money, store it as integer minor units, never a float."

The first is a historical note; the second is directly usable in reasoning. Those three
properties are what [[holding-quality]] grades, and what makes a holding a **machine-usable
reasoning primitive** — a unit of judgment an agent can retrieve, test for fit, and apply
directly instead of re-deriving it from scratch.

Two things follow from handing an agent primitives instead of a blank page:

- **Anchoring.** The agent starts from a rule that has already been vetted, not from an
  open-ended search where fluent-but-wrong output is the risk. Any deviation is explicit —
  it must be [[distinguishing|distinguished]] or [[overruling|overruled]], not silently
  skipped.
- **Extension to new questions.** Because a holding encodes a *principle*, not just a past
  outcome, it can be carried to questions that have not been decided yet — letting settled
  judgment reach novel cases. See [[validating-holdings-with-agents]].

## Relationships

- Applied through [[stare-decisis]].
- An applicable holding from a prior case is a [[precedent]].
- Quality criteria live in [[holding-quality]].
- Whether a holding applies to a new context is decided by [[context-matching]].
- A holding that does not fit is set aside via [[distinguishing]]; one that is wrong is
  changed via [[overruling]].
- Applied to a new decision — with a citation — via [[following]].
- Only the necessary rule is a holding; the rest is dicta — see [[holding-vs-dicta]].
- A holding is a [[policy-vs-directive|policy, not a directive]] — the control-side reading of why it must be conditional and generalizable.

## Open questions

- How granular should a holding be — one rule per decision, or several?
- Can a holding be extracted reliably from an existing prose ADR, or must it be authored deliberately?
- What minimal structure makes a holding reliably machine-applicable without losing the
  nuance that makes it trustworthy?

## Sources

- [[nygard-adr-2011]] — the decision-record format holdings extend.
- [[karpathy-llm-wiki]] — the knowledge-compounding pattern this wiki follows.
- [[lawschooltoolbox-holding-dicta]] — what separates a holding from non-binding commentary.
- [[dhar-can-llms-generate-add-2024]] — whether an LLM can author a decision from its context.
