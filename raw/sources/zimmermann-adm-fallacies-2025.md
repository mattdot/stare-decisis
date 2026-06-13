---
source_url: https://ozimmer.ch/practices/2025/09/01/ADMFallacies.html
captured: 2026-06-12
publisher: ozimmer.ch (Olaf Zimmermann)
title: "Seven Architectural Decision Making Fallacies (Zimmermann, 2025)"
---

# Seven Architectural Decision Making Fallacies (and Ways Around Them) — Olaf Zimmermann

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://ozimmer.ch/practices/2025/09/01/ADMFallacies.html> (2025-09-01, updated 2025-10-27).
> "No AI was used to write this post."

When making Architectural Decisions, biases and misconceptions are common; the "why this
design?" answer captured in an ADR may then have little to do with actual requirements and
context. Motivating example: "We will build our online shop as microservices because our
cloud provider does that successfully…" — at least three fallacies at once.

## The seven fallacies (the "not-to-do list")

1. **Blind flight** — skip context modeling and requirements; don't make quality goals
   (NFRs) specific and measurable.
2. **Following the crowd** — what works for others will work for you (lemming effect,
   *argumentum ad populum*).
3. **Anecdotal evidence** — base the whole argument on one past success/failure.
4. **Blending whole and part, or class and instance** — one bad pattern damns the whole
   style; one good one blesses it.
5. **Abstraction aversion** — decide concepts, technologies, and products at once in a
   single mashup ADR.
6. **Golden hammer / silver bullet** — one size fits all; searching for alternatives is
   wasteful.
7. **Time dimension deemed irrelevant** — past evidence stays valid forever; architectures
   don't drift or erode.

**Bonus fallacy: AI über-confidence** ("Sorcerer's Apprentice"). Using generated design
advice without quality assurance is a risk; accountability is an issue. If you bake a
fallacy into a prompt, a "stochastic parrot" trained on both good sources and known fallacy
uses will reflect it back.

## Countermeasures (how to get it right)

1. Agree on **landing zones / operating range**; make context explicit; elicit specific,
   measurable (SMART) NFRs.
2. Apply a recognized method/heuristics when moving from analysis to design; reuse is a
   smell unless requirements are checked.
3. Provide **balanced, fair judgments** — SMART NFRs as criteria; make tradeoffs and
   **confidence levels** explicit; Résumé-Driven Development is an anti-pattern.
4. **Divide and conquer** — don't mix system-wide and local arguments in one ADR; separate
   pattern choices from technology/product choices into related-but-separate ADRs.
5. **Navigate between abstract and concrete** — watch for is-a relationships; "don't compare
   carrots with parrots"; abstraction-refinement violations creep in over time.
6. **Grow your toolbox** — stay curious; AD making is a team sport.
7. **Look back and think ahead** — make the architecture's expected lifecycle explicit
   (disposable vs durable); set a **review due date** for early ADs; add a time dimension to
   consequences; re-run old evaluations before reusing them as arguments.

General: AD making is a team sport; group decision making (e.g., an architecture board)
mitigates the risk of falling for a fallacy. Related general biases: confirmation bias, law
of the instrument, not-invented-here, stereotyping.
