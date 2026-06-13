---
title: "Karpathy — LLM Wiki"
tags:
  - source
---

## Citation

Andrej Karpathy. *LLM Wiki.* Public gist, 2026.
<https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f>

## One-line takeaway

Instead of re-retrieving raw documents at query time (RAG), have an LLM incrementally
build and maintain a persistent, interlinked markdown wiki — knowledge is compiled once
and kept current, not re-derived on every question.

## Summary

- **Three layers:** immutable **raw sources** → an LLM-maintained **wiki** of markdown
  pages → a **schema** file (`CLAUDE.md` / `AGENTS.md`) that tells the LLM how to
  ingest, query, and maintain it.
- **Operations:** *ingest* (read a source, summarize, integrate across pages, update
  the index, log it), *query* (read the index, drill in, answer with citations, file
  good answers back), *lint* (find contradictions, stale claims, orphans, gaps).
- **Index + log:** `index.md` is a content catalog; `log.md` is an append-only,
  greppable timeline.
- **Why it works:** the bottleneck in a knowledge base is bookkeeping, not thinking —
  and LLMs do bookkeeping tirelessly. The human curates sources and asks questions; the
  LLM does everything else. Kin to Vannevar Bush's Memex.

## What it contributes to the thesis

This is the **structural pattern** for this entire repository. The thesis — holdings
applied under [[stare-decisis|stare decisis]] — is itself an argument about *not
re-deriving judgment every time*, which is the same move Karpathy makes for *knowledge*.
The wiki both **describes** the holdings model and **is built using** the LLM-wiki
method. The `AGENTS.md` schema, [[catalog]], and [[log]] all follow this source.

## Pages it touched

- [[index]] · [[agent-reasoning-loop]] · [[machine-usable-reasoning-primitive]] ·
  [[context-matching]] · [[holding-schema]] · `AGENTS.md`
