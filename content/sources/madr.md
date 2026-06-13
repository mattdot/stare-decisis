---
title: "MADR — Markdown Architectural Decision Records"
tags:
  - source
---

## Citation

*MADR: Markdown Any Decision Records.* <https://adr.github.io/madr/>

## One-line takeaway

A structured Markdown template for decision records that adds explicit
**considered options** and **decision drivers** to the basic ADR, making the tradeoff
reasoning legible.

## Summary

- Builds on the [[architectural-decision-record|ADR]] idea with a richer, consistent
  template: context and problem statement, decision drivers, considered options,
  outcome, and consequences.
- Designed to be tool-light: plain Markdown, versioned in the repo.
- **The acronym changed.** As of v3.0.0, MADR stands for "Markdown **Any** Decision
  Record" (formerly "Markdown *Architectural* Decision Record") — a deliberate widening
  to cover [[decision-record|any decision type]], per
  [[zimmermann-any-decision-records-2021|Zimmermann (2021)]].

## What it contributes to the thesis

MADR is the most relevant **template** to extend. Its "decision drivers" and "considered
options" are already close to the conditions and tradeoffs a [[holding]] needs — which
makes it a natural host for a first-class holding field. See [[holding-schema]] and the
provenance thread in [[open-questions]].

## Pages it touched

- [[architectural-decision-record]] · [[decision-record]] · [[holding-schema]] ·
  [[zimmermann-any-decision-records-2021]]
