---
title: Holding quality
tags:
  - concept
---

## Definition

**Holding quality** is the set of properties that make a [[holding]] durable and
usable rather than too broad, too narrow, or untestable.

## The properties of a good holding

- **Load-bearing** — it is the rule that was *necessary* to the decision, not surrounding
  commentary. The legal necessity test for separating holding from dicta applies here too:
  see [[holding-vs-dicta]].
- **Conditional** — it states the circumstances under which it applies. ("For systems
  requiring high-throughput streaming and replayability…")
- **Tradeoff-bearing** — it expresses a directional preference or tradeoff, not a
  context-free fact.
- **Generalizable** — it reaches beyond the original decision to a class of cases.
- **Evergreen** — it reads as a standing rule, not a dated event. The decision is
  point-in-time ("we chose Kafka on this date"); the holding is timeless ("for systems with
  X, prefer Y") — no dates or "recently/now" baked in. When it stops being true, it is
  [[overruling|overruled]], not edited.
- **Actionable** — it can be matched, applied, or deliberately overridden by both
  humans and agents.

## Why it matters

The whole model rests on holdings being good enough to apply safely. A holding that is
too broad fires everywhere and misleads; one too narrow never matches a second case;
one that is untestable cannot be evaluated or [[overruling|overruled]] on evidence.

## Relationships

- Qualifies a [[holding]].
- Determines how reliably [[context-matching]] can succeed.
- Downstream of [[decision-triage]]: triage decides *whether* to extract a rule; holding
  quality decides *whether the rule is any good*.
- A candidate for a gradeable rubric — see [[open-questions]].

## Open questions

- Is there a repeatable rubric or score for holding quality?
- Can an agent self-check a drafted holding against these properties before filing it?
- **Auditability:** expert legal benchmarks find models reach right answers through opaque
  reasoning ([[scale-prbench-legal-2025]]); an explicit holding is meant to make the
  reasoning path inspectable. Is auditability itself a gradeable property of a holding?

## Sources

- [[lawschooltoolbox-holding-dicta]] — the necessity test that filters load-bearing rules.
- [[dhar-can-llms-generate-add-2024]] — LLM-authored decisions still fall short of human-level quality.
- [[scale-prbench-legal-2025]] — models reach correct answers via opaque, low-auditability reasoning.
