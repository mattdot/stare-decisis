---
title: Open questions
tags:
  - synthesis
---

These are the threads the wiki develops with research and prior art to pressure-test
the [[index|thesis]]. Each should grow into its own analysis (and pull in
[[catalog|sources]]) as it matures.

## Provenance

- [[architectural-decision-record|ADRs]] and [[madr|MADR]] as the starting point — what
  they get right, and exactly where the [[holding]] abstraction extends them.

## Holding quality

- What separates a durable, well-scoped [[holding]] from one too broad, too narrow, or
  untestable? Is there a gradeable rubric? See [[holding-quality]].
- Only the *necessary* rule is a holding; the rest is dicta. Can an agent reliably make
  that cut when extracting a rule from prose? See [[holding-vs-dicta]].

## Agent-authored decisions

- When no holding applies, can an agent *generate* a sound decision from context? Early
  evidence: frontier models do this relevantly but below human level
  ([[dhar-can-llms-generate-add-2024]]); the capability trades off against model scale
  and adaptation.
- How fast is reasoning improving, and does that close the gap? Capability climbs steadily
  on expert legal benchmarks, but answer accuracy outpaces *auditable* reasoning. See
  [[reasoning-quality-trend]].

## Conflict and precedence

- When multiple [[precedent|precedents]] apply and contradict, what resolves them?
  Recency? Specificity? An explicit hierarchy? See [[binding-vs-persuasive-precedent]].

## Overruling and propagation

- How is a [[holding]] retired or amended, and how does that change propagate to agents
  that depend on it? See [[overruling]].
- Architectures drift; evidence expires. [[zimmermann-adm-fallacies-2025|Zimmermann (2025)]]
  argues for a **review due date** on decisions and re-running old evaluations before
  reusing them — should a holding carry an expiry or review trigger?

## Immutability vs. mutability of the record

- Should a decision record (and the holding it carries) be **strictly append-only** —
  supersede, never edit ([[azure-waf-adr|Azure WAF]], [[konishi-adr-operations|Konishi]],
  [[mcilreavy-adrs-write-and-read|McIlreavy]]) — or a **living document** edited in place
  with date-stamped notes ([[joelparkerhenderson-adr-examples|Joel Parker Henderson]]:
  "in practice, mutability has worked better")? The wiki's own `raw/` → `content/` split
  takes both sides: immutable sources, revisable holdings. Which model keeps a body of
  precedent both trustworthy and current for agents?

## Enforcement and validation

- Recording a holding is not enforcing it. Can an agent reliably detect when code violates
  a holding? Early evidence: compliance is easy, violations are hard, "can't tell" is
  hardest ([[su-llm-adr-violations-2026]]). See [[decision-fitness-function]] and
  [[validating-holdings-with-agents]].

## Context matching

- How is "sufficiently similar context" defined precisely enough for an agent to match
  against — structured conditions, semantic retrieval, or both? See [[context-matching]].

## Representation

- What machine-readable [[holding-schema|schema]] makes holdings retrievable and
  applicable without losing the nuance that makes them trustworthy?
- A holding that is never retrieved fails open — the agent silently reverts to reasoning
  from scratch. [[holding-activation]] addresses this by preloading high-value holdings into
  `AGENTS.md`; the residual question is what stays inline vs. linked, and how an
  [[overruling]] keeps the instructions from pointing at a retired rule.
- An empty retrieval on a novel, consequential question is a signal to **record** one —
  [[coverage-gap-prompt|coverage-gap prompting]] turns gaps into a recording backlog. Open:
  what threshold (novelty, consequence, recurrence) should trigger an active prompt.
- Should the **citation graph** — which decisions [[following|follow]] which holdings — be
  first-class, so an [[overruling]] can propagate to every decision that relied on the
  retired holding? Likely valuable but **premature to build**; parked until the simpler
  model is proven.

## Adjacent fields (prior work to ingest)

- **Policy-as-code** and **rule engines** — encoding decisions as executable rules; the
  [[decision-fitness-function]] is this idea applied to holdings.
- **Case-based reasoning (CBR)** — retrieve-and-adapt from a case library; the closest
  AI analogue to stare decisis.
- **Design rationale** research — DRL, IBIS, QOC (Questions, Options, Criteria) — prior
  attempts to capture *why*. Surveyed in [[zimmermann-any-decision-records-2021]];
  candidates for their own pages.
- **Decision scope and triage** — [[zimmermann-any-decision-records-2021|Zimmermann (2021)]]
  on "any decision record" and the significance test; see [[decision-triage]].
- **Knowledge representation** — typed edges, provenance, superseded-not-deleted
  (themes echoed in the [[karpathy-llm-wiki|LLM Wiki]] discussion).

## Counterarguments to take seriously

- Does enforced precedent entrench *bad* decisions faster than it spreads good ones?
- Is "context" in software too high-dimensional for reliable [[context-matching]]?
- When is reasoning from scratch actually cheaper and better than retrieval?
- Consistency is bounded by [[precedent-coverage]]: an org records only a fraction of what
  it decides, so the precedent space is sparse and the agent free-reasons in the gaps.
  Recording more is the only way to fill it — in tension with [[decision-triage]].
- The borrowed authority is weaker than the borrowed structure. The closest legal analogue
  to a [[decision-record]] is the **judicial opinion**, not the case — and *authorship* is not
  where the two differ (a judge writes the opinion; an engineer, an agent, or both draft the
  record). Authority comes not from who drafts either one but from **ratification** — the
  court's for an opinion, the reviewers' for a record. What does *not* transfer is the
  ratifier's **neutrality**, the **adversarial** argument that precedes the ruling, and
  **appeal**: a record is ratified by non-neutral colleagues with no appellate check, so how
  much weight it can claim is open. A *partial* mitigation:
  [[holbreich-adr-method-2025|Holbreich's]] **Advice Process** (Harmel-Law) makes consulting
  the affected and the expert — including dissenters — mandatory and recorded, reintroducing
  non-binding adversarial input without consensus or veto. It narrows the gap; it adds no
  neutral arbiter or appeal. See [[validating-holdings-with-agents]].
