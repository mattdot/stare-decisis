---
title: Decision record
tags:
  - concept
---

## Definition

A **decision record** is the durable artifact capturing a single decision: the choice
made, its context, and its rationale. Its closest legal counterpart is the **judicial
opinion** — the reasoned writeup a [[holding]] is extracted from — rather than the whole
*case* (the dispute, the facts, and the opinion together). The colloquial shorthand
"decision record = case" works because, as with citing "the case," what you actually cite is
the written opinion. In this wiki the key claim is that a decision record should also carry
a **[[holding]]** — the reusable rule the decision stands for.

The analogy breaks not on *authorship* but on where **authority** comes from. Who drafts a
record — engineer, agent, or both — is not what gives it force: a decision record becomes the
team's decision only when reviewers **ratify** it. What does not transfer from law is the
court's **process** — a judicial opinion comes from a neutral party after adversarial argument
and is subject to appeal, whereas a record is ratified by colleagues with no opposing party and
no appellate check. That makes an engineering holding *ratified but not contested or tested*,
where a judicial one is both. See [[open-questions]].

## Architecture is just one type of decision record

The decision-record format is **not architecture-specific.** The
[[architectural-decision-record|ADR]] is the best-known instance, but it is one type
among many. The *same* lightweight record — context, options, decision, rationale,
consequences — can capture decisions across a wide range:

- **Architectural** — system-wide, costly-to-change technical decisions (the classic [[architectural-decision-record|ADR]]).
- **Design** — component-level decisions that do not rise to architectural significance but are still worth recording.
- **Strategic** — direction-setting decisions (e.g., cloud strategy, build-vs-buy, platform bets).
- **Managerial / organizational** — team structure, ways of working, governance.
- **Operational / everyday** — recurring choices that benefit from a written rationale.

This is the argument [[zimmermann-any-decision-records-2021|Zimmermann (2021)]] makes when
he reframes the format as the **"Any Decision Record"** — and why [[madr|MADR]] re-coined
its acronym to *Markdown Any Decision Record*. "All architecture is design, but not all
design is architecture," and not all decisions are architecture at all.

Why this matters for the thesis: a [[holding]] is a *reusable rule*, and reusable rules
are worth extracting from **any** of these decision types, not only architectural ones.
Restricting decision records to architecture would needlessly shrink the body of
precedent that [[stare-decisis|stare decisis]] can draw on.

## Not every decision deserves a record

Widening the scope does not mean recording everything. Which decisions are worth
capturing — and which are worth promoting into a reusable [[holding]] — is a triage
question. See [[decision-triage]].

## Not every record establishes a new holding

Even among records worth keeping, only some create a *new* rule. A decision record can be:

- **Holding-creating** — it settles a question for the first time and emits a reusable [[holding]].
- **Holding-applying** — it relies on existing holdings and creates no new rule; its value
  is the cited outcome. See [[following]].

Most records, like most court cases, are holding-applying. A decision that relies on a
prior holding should **cite** it; a decision that narrows one cites it via
[[distinguishing]]. Either way the record links back to the holdings it used.

## Why it matters

The decision record is the container. Whether it is merely documentation or part of a
reasoning *system* depends on whether it externalizes a holding that future decisions —
human or agent — can apply. Broadening the container (any decision type) and disciplining
what goes in it (triage) together determine how rich and trustworthy that body of
precedent becomes.

## Relationships

- The architecture-scoped form is the [[architectural-decision-record]]; [[madr|MADR]]
  is a common template that now spans *any* decision type.
- Carries a [[holding]] as its reusable payload.
- What is worth recording (and worth turning into a holding) is decided by [[decision-triage]].
- Becomes a [[precedent]] when its holding applies to a later case.

## Open questions

- Should the holding be a first-class field in the record format, or derived on demand?
  In practice it works well as **an additional section in the deciding record**, authored
  at decision time and carried with the case — see [[holding-activation]].
- How do records and holdings stay in sync when one is revised?
- Do different decision *types* (architectural vs. strategic vs. operational) need
  different holding shapes, or does one [[holding-schema|schema]] cover them all?

## Sources

- [[nygard-adr-2011]]
- [[madr]]
- [[zimmermann-any-decision-records-2021]]
- [[jsanca-engineering-failure-records]] — failure records as another decision-record type.
- [[mcilreavy-adrs-write-and-read]] — "context, not conclusions."
- [[konishi-adr-operations]] — the operating model that keeps records alive.
- [[holbreich-adr-method-2025]] — the record prevents *blind acceptance or blind reversal*; the Advice Process as a partial answer to the authority gap.
