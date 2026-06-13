---
title: "Zimmermann — ADR = Any Decision Record? (2021)"
tags:
  - source
---

## Citation

Olaf Zimmermann (ZIO). *ADR = Any Decision Record? Architecture, Design and Beyond.*
23 Apr 2021 (updated 6 Sep 2022).
<https://ozimmer.ch/practices/2021/04/23/AnyDecisionRecords.html>

## One-line takeaway

The decision-record format is not architecture-specific: architectural decisions are
just one type, and the same lightweight record can capture design, strategic,
managerial, and even everyday decisions — so MADR was re-coined "Markdown **Any**
Decision Record."

## Summary

- **Architectural significance is a spectrum, not a binary.** Worked examples (JabRef
  query syntax → changelog → Winery file-naming) show decisions ranging from clearly
  architectural to clearly not — yet all still read well as records.
- **An architectural significance test** of seven criteria (business value/risk,
  stakeholder concern, unusual quality-of-service, external dependencies, cross-cutting
  impact, first-of-a-kind, prior trouble) lets teams quickly triage what is significant.
- **The format generalizes upward and outward.** Strategy (Gregor Hohpe: "a series of
  meaningful decisions"; options-as-deferral), management/re-org decisions, and personal
  choices all fit the same Y-Statement / MADR shape.
- **Triage is essential.** Not all decisions are worth capturing; checklists and a
  "Definition of Done" help decide what to record and when a decision is settled.
- **Rich related work** on decision capture: design rationale, QOC (Questions, Options,
  Criteria), IBIS / dialogue mapping, Structured Decision Making, wicked problems, and
  the social-psychology "just because" effect (almost any justification beats none).
- **Consequence:** MADR v3.0.0 repurposed the acronym from "Markdown *Architectural*
  Decision Record" to "Markdown *Any* Decision Record."

## What it contributes to the thesis

This source supplies the strongest external warrant for a claim the wiki makes about the
[[decision-record]]: **architecture is just one decision type among many.** It widens the
container so that a [[holding]] — the reusable rule the thesis cares about — can be
extracted from strategic, organizational, and operational decisions, not only
architectural ones. The seven-criteria significance test is a concrete triage rubric that
feeds [[decision-triage]] and informs [[holding-quality]] (which decisions are even worth
turning into a reusable rule). Its related-work list (QOC, IBIS, design rationale) gives
sources for the adjacent-fields thread in [[open-questions]].

No contradiction with the thesis. It does **correct a factual detail**: [[madr]] now
stands for "Markdown Any Decision Record," not "Architectural."

## Pages it touched

- [[decision-record]] · [[architectural-decision-record]] · [[decision-triage]] ·
  [[holding-quality]] · [[madr]] · [[open-questions]] · [[olaf-zimmermann]]
