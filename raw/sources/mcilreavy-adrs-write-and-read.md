---
source_url: https://m7y.me/post/2025-12-23-architecture-decision-records/
captured: 2026-06-12
publisher: m7y.me (Paul McIlreavy)
title: "ADRs That People Actually Write and Read (McIlreavy)"
---

# Architecture Decision Records That People Actually Write and Read — Paul McIlreavy

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://m7y.me/post/2025-12-23-architecture-decision-records/> (2025-12-23).

An ADR isn't a design document or a spec. "It's a record of a decision — a fork in the
road where you went left instead of right, and why." Audience: future you, new team
members, auditors, and the person who wants to revisit the decision.

ADRs aren't meant to shut down debate — they make debate productive. They don't say "no,
we decided"; they say "here's what we knew at the time, here's what we optimised for,
here's what we traded off." The conversation can then focus on **what's changed** rather
than relitigating from scratch.

## Template that gets used

Status / Date / Deciders / Consulted-Informed / Context / Decision / Reasoning /
Consequences / **Alternatives**. No fields nobody fills in.

- **Alternatives is the most important section** — proves you evaluated options rather than
  going with the first idea; helps future readers understand the decision *space*.
- **Reasoning needs specifics, not vibes** — "supports horizontal scaling via read replicas,
  which we expect to need when we exceed 10,000 concurrent users" beats "more scalable."
- **Consequences must include negatives** — all-upside means dishonest or under-thought.
- **Deciders means deciders, not attendees** — specific names so you know who to ask.
- Status changes are append-only; supersede, don't delete.
- **ADRs are not a blame tool** — the Deciders field exists so you know who to ask
  questions, not who to blame. "A decision that was reasonable given the information
  available at the time doesn't become wrong because circumstances changed."

## Workflow

Write the ADR **during** the decision (writing it after is archaeology). Better: draft
*before* and use it to structure the discussion. Number them, give a lifecycle, store
them in the repo, reference them in PRs ("Implements ADR-015").

## When not to write one

Heuristic: "Would I regret not having this written down in six months?" Write if the
decision is difficult/expensive to reverse, likely to be questioned, part of a repeated
pattern, or relevant to compliance/security/audit.

The point is context, not conclusions: "we chose Postgres" is easy to reconstruct from the
codebase; the constraints, alternatives, and trade-offs are not. That context is the
institutional memory ADRs preserve. "The best ADRs are the ones you're grateful to find."
