---
title: "Holbreich — Architecture Decision Records: A Tool for Experienced Engineers (2025)"
tags:
  - source
---

## Citation

Alexander Holbreich, "Architecture Decision Records: A Tool for Experienced Engineers,"
*alexander.holbreich.org*, 8 February 2025.
<https://alexander.holbreich.org/adr_method/>

## One-line takeaway

ADRs exist to prevent two failures — *blindly accepting* or *blindly changing* a past
decision whose rationale was never recorded — and Harmel-Law's **Advice Process** supplies a
non-binding adversarial input step that an autonomous decider can borrow.

## Summary

- Restates [[michael-nygard|Nygard's]] founding motivation, in his words: a newcomer who
  doesn't understand a past decision can only **blindly accept** it ("with all the negative
  consequences") or **blindly change** it ("damaging the project's overall value without
  realizing it"). The ADR exists to prevent both.
- ADRs are lightweight: **Context** (why), **Decision** (what and why), **Consequences**
  (trade-offs). The value is recoverable rationale "even months or years later."
- The author's process is built on Andrew Harmel-Law's **Advice Process**:
  1. anyone (or any team) can make the decision;
  2. before deciding, they **must consult** everyone meaningfully affected *and* people with
     expertise — and **must record** the advice;
  3. **no consensus is required and there is no veto** — the decision-taker need not agree,
     but must seek, hear, and record the input.
- The "where to get advice" checklist explicitly includes "people who would **disagree** with
  you — you will discover new consequences," plus routing rules (API → Staff Engineering;
  security → IT security; product/UX → PMs).
- Observed culture split: engineers from empowered backgrounds used ADRs as leverage; others
  doubted a decision would be honored without a titled approver — an **authority /
  enforcement-belief** tension.

## What it contributes to the thesis

Two threads.

1. **Nygard's blind-accept / blind-change framing is the stare-decisis problem at the origin
   of ADRs.** Applying a past decision without its rationale is blind [[following]]; reversing
   it without its rationale is blind [[overruling]]. A recorded [[holding]] is precisely what
   prevents both — strong corroboration of the core thesis, now citable on the operations it
   names.
2. **The Advice Process is a partial mitigation of the ratified-but-not-neutral authority limit.**
   The wiki's standing caveat is that an engineering holding lacks the judge's neutrality,
   adversarial argument, and appeal (see [[decision-record]], [[open-questions]]). The Advice
   Process reintroduces *structured, non-binding adversarial input*: mandatory consultation of
   the affected and the expert, deliberately including dissenters, with the advice recorded.
   It is the closest engineering analogue to adversarial argument and a candidate model for
   how an autonomous agent should gather input before minting a new holding. It **narrows** the
   authority gap rather than closing it — there is still no neutral arbiter and no appeal.

## Pages it touched

- [[following]] · [[overruling]] · [[decision-record]] · [[validating-holdings-with-agents]] ·
  [[michael-nygard]] · [[open-questions]]
