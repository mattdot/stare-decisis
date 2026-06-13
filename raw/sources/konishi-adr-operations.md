---
source_url: https://hidekazu-konishi.com/entry/architecture_decision_records_templates_and_operations.html
captured: 2026-06-12
publisher: hidekazu-konishi.com
title: "ADRs: Templates and Operational Patterns (Konishi)"
---

# Architecture Decision Records: Templates and Operational Patterns — Hidekazu Konishi

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://hidekazu-konishi.com/entry/architecture_decision_records_templates_and_operations.html>
> Published 2026-05-08.

Thesis: almost every team tries ADRs; almost none are still maintaining them two years
later. The failure pattern — **"Decision Documentation Theater"** — has little to do with
which template was picked. The difference is operational: where records live, when they
get written, who reviews them, what happens when the world moves on.

## The four real goals of ADRs

1. **Preserve rationale, not just choice.** A PR title tells you what changed; an ADR
   tells you *why* it was right at the time, which constraints applied, what was rejected.
2. **Force a decision to actually be made.** A Status field that must be Proposed/Accepted
   turns drift into commitment. "The act of writing the ADR is often more valuable than
   the ADR itself."
3. **Distribute knowledge across the team** (against bus-factor of 2–3 senior engineers).
4. **Reduce the same argument being had repeatedly** — "we already decided this, here is
   why, link."

## Why most teams fail

- The format gets chosen but the **operating model** does not (when required, who reviews,
  where it lives).
- ADRs stored where engineers don't look (Confluence/SharePoint/Notion away from code).
  ThoughtWorks 2016: store ADRs in source control, in the same repo as the code.
- Records describe trivial or cosmic decisions but skip the **load-bearing** ones.

## Three formats

- **Nygard** (Title / Status / Context / Decision / Consequences): small, immutable after
  acceptance, Consequences forces honesty (positive + negative together). Doesn't require
  listing rejected alternatives; no fields for who decided/was consulted.
- **MADR** (4.0.0, Sept 2024): a superset of Nygard. Adds YAML front matter (status, date,
  decision-makers, consulted, informed — a RACI-style four-role split), decision drivers,
  **required** considered options, decision outcome, consequences, optional Confirmation
  (how you'll know it was implemented), and per-option Pros and Cons. Makes rejected
  alternatives first-class.
- **Y-Statement** (Zimmermann): one structured sentence — "In the context of …, facing …,
  we decided for … and against …, to achieve …, accepting that …." A compact decision log
  for many small choices; the "Y" forces the *why*.

## Lifecycle and operations

- States: **Proposed → Accepted → Deprecated / Superseded by ADR-NNNN.** Accepted is
  immutable in practice (only typo/link fixes). If the conclusion changes, write a new ADR
  that supersedes the old one; "the truth of the architecture is the full chain of ADRs,
  not the latest one."
- PR-based review is the default; large decisions get an architecture-review meeting first,
  but the PR remains canonical.
- **Quarterly review cadence**: mark stale ADRs Deprecated; find decisions made repeatedly
  that lack an ADR; check ADRs referenced from deleted code.
- **Link from code** at each architectural seam (one link per seam). "If `grep -r 'docs/adr/'
  src/` returns zero results, the practice is failing silently." Link tickets and diagrams
  bidirectionally.
- Maintain an **index file** listing every ADR by number, title, status — the
  trust-over-time property.
- First ADR (0000) records the decision to use ADRs.

## Seven failure patterns ("Decision Documentation Theater")

The first five are the only five; trivial-not-load-bearing; advocacy documents (no
negatives); editing after acceptance; stored where engineers don't look; decision drift
without ADR updates; the single owner.

Notes that the "why behind decisions matters more, not less, when AI agents draft
increasing fractions of the code."
