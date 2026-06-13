---
title: Holding schema
tags:
  - synthesis
---

## What this is

A first sketch of how a [[holding]] could be represented as data so it is both
human-readable and a machine-usable reasoning primitive. This is a **draft for
pressure-testing**, not a settled standard — see
[[open-questions]].

## Draft fields

| Field            | Purpose                                                            |
| ---------------- | ----------------------------------------------------------------- |
| `id`             | Stable identity for citation, conflict-keying, and [[overruling]]. |
| `statement`      | The rule itself: conditional and tradeoff-bearing.                |
| `applies_when`   | Explicit [[context-matching]] conditions (the predicate).         |
| `prefers` / `over` | The directional tradeoff being expressed.                       |
| `authority`      | [[binding-vs-persuasive-precedent\|binding or persuasive]].        |
| `derived_from`   | Link to the originating [[decision-record]].                      |
| `status`         | `active`, `distinguished-elsewhere`, `superseded`.                |
| `supersedes`     | Prior holding `id` this one [[overruling\|overrules]], if any.     |

## Example (illustrative)

```yaml
id: holding-0007
statement: >
  Prefer log-based streaming platforms over queue-based systems when high-throughput
  streaming, replayability, and ecosystem integration are required and operational
  complexity is acceptable.
applies_when:
  - requires: [high-throughput-streaming, replayability, ecosystem-integration]
  - tolerates: operational-complexity
prefers: log-based-streaming
over: queue-based-messaging
authority: persuasive
derived_from: "[[decision-record|ADR: event backbone]]"
status: active
```

## Open design tensions

- **Structure vs. nuance.** Too much structure loses the judgment that makes a holding
  trustworthy; too little makes it unmatchable. See [[holding-quality]].
- **Predicate language.** How expressive should `applies_when` be — tags, a small DSL,
  or natural language checked by a model?
- **Typed relationships.** Should links between holdings (`supersedes`, `contradicts`,
  `extends`) be typed edges rather than bare links?

## Relationships

- Encodes a [[holding]] for the [[agent-reasoning-loop]].
- Drives [[context-matching]].

## Sources

- [[karpathy-llm-wiki]] — markdown + frontmatter as a lightweight knowledge substrate.
