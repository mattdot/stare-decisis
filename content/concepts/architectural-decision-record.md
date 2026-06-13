---
title: Architectural Decision Record (ADR)
tags:
  - concept
---

## Definition

An **Architectural Decision Record (ADR)** is a short document capturing a single
architecturally significant decision: its context, the decision, and its consequences.
Popularized by [[michael-nygard|Michael Nygard]] (2011); [[madr|MADR]] is a widely used
template.

## Why it matters

ADRs are the closest existing practice to this wiki's thesis, and its starting point.
They are valuable but limited: typically too tied to architecture, too specific to a
single instance, and not easily reusable for future decision-making — especially by
agents. The [[holding]] abstraction is the proposed extension that closes that gap.

Note that the ADR is just **one type** of [[decision-record]]. As
[[zimmermann-any-decision-records-2021|Zimmermann (2021)]] argues, the same format
captures design, strategic, managerial, and everyday decisions too — architecture is the
best-known instance, not the whole category.

## What it gets right / where it stops

- **Right:** lightweight, versioned with the code, captures context and rationale.
- **Stops at:** the specific instance. An ADR records *what* was decided, not a
  portable rule for the *next* similar decision.

## Relationships

- A specialization of the [[decision-record]] — one type among many.
- [[madr|MADR]] is a concrete template.
- Whether a decision rises to architectural significance is a [[decision-triage]] question.
- Extended by attaching a [[holding]] and applying it under [[stare-decisis]].

## Open questions

- Can existing ADR corpora be mined to extract holdings retroactively?

## Sources

- [[nygard-adr-2011]]
- [[madr]]
- [[zimmermann-any-decision-records-2021]]
- [[azure-waf-adr]] — a vendor ADR standard: significance filter, confidence level, append-only.
- [[konishi-adr-operations]] — why ADRs fail (operations, not format).
- [[mcilreavy-adrs-write-and-read]] — "context, not conclusions"; Alternatives is key.
- [[joelparkerhenderson-adr-examples]] — canonical template collection; fitness functions.
