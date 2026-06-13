---
title: Stare decisis
tags:
  - concept
---

## Definition

**Stare decisis** (Latin: "to stand by things decided") is the practice of applying
prior [[holding|holdings]] to future decisions when the contexts are sufficiently
similar. In this wiki it is the *application model* — the discipline that makes a
collection of decision records behave like a system.

## Why it matters

A pile of [[holding|holdings]] is inert. Stare decisis is what makes them
load-bearing: holdings are consulted *before* new reasoning begins, similar contexts
produce similar decisions, and departures require explicit justification rather than
silent divergence.

For human teams this is a norm. For agents it becomes a **default decision policy** —
see [[agent-reasoning-loop]].

## In practice

- **Consult before deciding.** Retrieve applicable holdings first.
- **Similar context → similar decision.** Consistency is the default, not the exception.
- **Deviation is explicit.** To depart, you must either [[distinguishing|distinguish]]
  the case (the holding does not apply here) or [[overruling|overrule]] the holding
  (the rule itself should change). The ordinary case is simply [[following]] it.

## Relationships

- Operates on [[holding|holdings]] and [[precedent|precedents]].
- Depends on [[context-matching]] to decide "sufficiently similar".
- Tempered by [[distinguishing]] and [[overruling]] so it does not ossify.
- Strength of obligation varies — see [[binding-vs-persuasive-precedent]].

## Open questions

- How strict should the default be? When does consistency become harmful rigidity?
- What is the minimum justification required to deviate?

## Sources

- [[nygard-adr-2011]]
- [[lii-stare-decisis]] — the authoritative definition; vertical/horizontal; binding vs. persuasive.
- [[legalclarity-stare-decisis]] — mechanics: distinguishing, first impression, overruling factors.
