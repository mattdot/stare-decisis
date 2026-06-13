---
source_url: https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record
captured: 2026-06-12
publisher: Microsoft Learn — Azure Well-Architected Framework
title: "Maintain an architecture decision record (ADR) — Azure WAF"
---

# Maintain an architecture decision record (ADR) — Azure Well-Architected Framework

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record>
> Last updated 2026-04-13.

An ADR is one of the most important deliverables of a solution architect: "your
architecture is the accumulation of its decisions." The ADR documents all key decisions,
including alternatives ruled out, for **architecturally significant requirements** — only
choices that affect the system's structure, key quality attributes, or are difficult to
reverse.

## Implement an ADR

- Start at the onset of a workload and maintain it throughout the lifespan; retroactively
  generate for brownfield workloads.
- **The ADR is an append-only log. Don't edit accepted records.** If a decision changes,
  write a new record that supersedes the original and link the two. This preserves the
  history of your thinking and makes it clear when and why the direction shifted.

### Suggested characteristics of an individual record

- Consistent template/anatomy across every record, including:
  - Problem statement with context
  - Options considered
  - Decision outcome — including important tradeoffs made
  - **Confidence level of the decision** (a significant decision may be made with low
    confidence; documenting that is useful for future reconsideration)
  - Status: Proposed, Accepted, or Superseded
- Break one decision into multiple if it has phases (short/mid/long-term); log each phase
  as its own record.
- Avoid hiding consequences intentionally or accidentally.
- Always include context and rationale — "a record without justification loses its value
  over time as stakeholders can't evaluate whether the decision still applies when
  circumstances change."
- Keep records pithy, assertive, on-topic, factual. Don't turn them into design guides;
  link supplemental material but the decision must stand alone.

## Workload documentation repository

Store the log openly with the workload's documentation. "A decision that's made but never
recorded will likely be forgotten, leading to repeated debates or later changes that
unknowingly contradict the original intent." Encourage a single source of truth for
reference, audits, and incident response. Template examples: the ADR GitHub org (adr.github.io).
