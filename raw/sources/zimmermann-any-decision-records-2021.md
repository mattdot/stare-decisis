---
source_url: https://ozimmer.ch/practices/2021/04/23/AnyDecisionRecords.html
captured: 2026-06-12
author: Olaf Zimmermann (ZIO)
title: "ADR = Any Decision Record? Architecture, Design and Beyond"
---

# ADR = Any Decision Record? Architecture, Design and Beyond

> Captured copy of the source for the wiki's `raw/` layer. Immutable. Original:
> <https://ozimmer.ch/practices/2021/04/23/AnyDecisionRecords.html>
> Olaf Zimmermann, 23 Apr 2021 (updated 6 Sep 2022).

## Content outline

1. Architectural Significance and Decision Making Criteria
2. Enter Design Decision Capturing
3. Strategic Decisions
4. Any Decision?
5. Related Work
6. New: Markdown Template for "Any Decision Records"
7. Wrap Up

Premise: if architectural decision records are so useful for capturing software design
rationale, why not extend their scope to organizational, managerial, strategic, and
even everyday decisions?

## Architectural significance and decision-making criteria

Definitions of an Architectural Decision (AD):

- Martin Fowler: "a decision that you wish you could get right early."
- Grady Booch: "a design decision that is costly to change."
- Zimmermann's three-part definition (2009): an AD (1) directly or indirectly determines
  non-functional characteristics (-ilities) of a system; (2) describes a concrete,
  architecturally significant design issue with several options and provides rationale
  for the outcome; (3) concerns the system as a whole or one or more core components.

**Architectural significance test** — seven criteria to assess significance quickly:

1. Impact on business value and risk?
2. Key stakeholder concern?
3. Unusual quality-of-service requirement (an order of magnitude beyond previous)?
4. About external dependencies that are uncontrollable, unpredictable, or unreliable?
5. Cross-cutting, system-wide impact?
6. First-of-a-kind character (novelty for the team)?
7. Caused bad experience and trouble in the past?

Decisions should be prepared, made, and captured at the **Most Responsible Moment (MRM)**,
and only the key ones documented thoroughly. A separate post proposes a "Definition of
Done" for AD making (five criteria).

## Enter design decision capturing

Following Booch: "all architecture is design but not all design is architecture" — an
`is-a` relation. Worked examples from JabRef and Eclipse Winery show a spectrum: a query
syntax decision is clearly architecturally significant; a human-readable changelog is
borderline; a file-naming (dasherization) convention does not pass the significance test
— yet the record still reads well and captures valuable information.

> Capturing key design decisions, even if not architecturally significant, is useful and
> possible.

## Strategic decisions

Gregor Hohpe ("Enterprise Integration Patterns"; "The Software Architect Elevator";
"Cloud Strategy") frames strategy as "a series of meaningful decisions," and uses an
options metaphor from finance (an option defers a decision; it has cost and value).
Management and (re-)organization decisions can be captured the same way — e.g., a
Y-Statement paraphrased for choosing the FROSST principles over Twelve-Factor App / IDEAL.

> Engineers make many decisions, strategists too (and everybody else). They should
> capture their decisions to preserve the decision drivers and rationale.

## Any decision?

Everyday examples (lunch, job offers, a hybrid car via a Y-Statement) show the format
generalizes. Capturing pros/cons can even unveil missed options and criteria (defer? buy
twice? car-sharing?).

> All complex problems require conscious decisions, which can and should be captured in a
> lean and recognizable/reproducible way.

## Related work

- **HCI:** Questions, Options, Criteria (QOC) diagrams (MacLean, Young, Bellotti, Moran,
  1990s); "design rationale" as the umbrella keyword. AD Mentor tool supports QOC.
- **Structured Decision Making (SDM):** environmental management choices; steps and tools.
- **Planning and sensemaking:** decision capturing and upfront QOC modeling help with
  complex/**wicked problems**; dialogue mapping and (g)IBIS tools.
- **Social psychology:** Langer/Blank/Chanowitz (1978) "Xerox experiment" — people comply
  more when *given a reason*, even a placebic one ("just because"). Takeaway: almost any
  justification beats none — but don't let template usage become cargo cult; provide
  decent rationale.

## New Markdown template for "Any Decision Records"

> The MADR project on GitHub repurposes and generalizes the acronym "MADR" from
> "Markdown Architectural Decision Record" to "Markdown Any Decision Record" in
> **Version 3.0.0** of the MADR template and tools.

## Wrap-up take-aways

- ADRs have entered the software-engineering mainstream; creating them pays off medium to
  long term.
- All architecture is design, but not vice versa; many non-architecturally-significant
  design decisions are still worth capturing.
- Not all decisions are worth capturing — **triage is required**; checklists and criteria
  help decide what to capture and when a decision is "done."
- Autonomous teams and technical leaders make managerial, organizational, and strategy
  decisions; MADR and Y-Statements can capture those too.
- Consequently, MADR now stands for **Markdown (template and tools for) Any Decision
  Records**.

Author: Olaf Zimmermann (ZIO), with feedback from Mirko Stocker and Oliver Kopp.
Y-Statements are Zimmermann's own template format.
