---
title: The reasoning-quality trend
tags:
  - synthesis
---

## What this is

A running read on **how fast LLM reasoning is improving** — and what that means for an
agent operating under [[stare-decisis]]. The thesis does not depend on models being good
reasoners today; it depends on their judgments being **consistent and auditable**. So the
trend matters in two directions: capability is climbing fast, *and* the climb does not by
itself fix the auditability gap the thesis targets.

## The climb (measured)

The clearest evidence is [[scale-prbench-legal-2025|PRBench Legal]] — 500 legal tasks built
with 182 domain experts, an expert-validated rubric, and a judge calibrated to human
agreement (80.2%). On its full legal board, capability rises steadily, generation over
generation:

| Era | Representative model | PRBench Legal |
|-----|---------------------|---------------|
| The "4.1 / o4" research era | gpt-4.1 | 36.48 |
| | o4-mini | 38.11 |
| Mid frontier | gemini-2.5-pro | 41.43 |
| | claude-opus-4-5-thinking | 44.21 |
| Current frontier | o3-pro | 49.67 |
| | gpt-5-pro | 49.89 |
| | claude-opus-4-6 (Non-Thinking) | 52.27 |

That is roughly a **+16-point climb** from the tier most prior research used to the current
frontier — a real, measured improvement on genuine legal reasoning, not a toy benchmark.

The earlier authoring evidence points the same way: [[dhar-can-llms-generate-add-2024|Dhar
et al. (2024)]] found GPT-4 could generate relevant design decisions zero-shot (below human
level), with the same capability reachable by smaller models given few-shot or fine-tuning
— capability trading off against scale and adaptation, and rising as both improve.

## The current frontier

[[anthropic-fable-5-mythos-5-2026|Claude Fable 5 / Mythos 5]] is the present top of the
curve — a "Mythos-class" tier positioned above Opus, with vendor claims of state-of-the-art
reasoning. Its placement here is **qualitative only**: the announcement publishes no legal
benchmark score, and the models do not appear on the PRBench legal board. They mark the
trend's direction while underscoring its measurement gap — capability claims outrun public,
auditable legal evaluation.

## Why the climb does not settle the thesis

Higher scores are not the same as trustworthy reasoning. Two expert legal benchmarks agree
on the residual weakness:

- **PRBench:** even top models fail to breach **0.40 on the hard subset**, and "models
  frequently reach correct conclusions through incomplete or opaque reasoning processes…
  where the reasoning path matters as much as the answer." Its weakest categories are
  **Process Transparency & Auditability** and **Handling Uncertainty**.
- **[[han-courtreasoner-2025|CourtReasoner]]:** frontier models produce **>60% invalid
  arguments** and **>53% irrelevant citations** when constructing judicial reasoning.

So the trend line for *answers* climbs faster than the trend line for *sound, auditable
reasoning paths*. That gap is exactly what this wiki's model addresses: anchoring an agent
to explicit [[holding|holdings]] applied under [[stare-decisis]] supplies a transparent,
inspectable reasoning path — the thing capability gains alone have not delivered. See
[[holding-quality]] (auditability as a designed-for property) and the
[[agent-reasoning-loop]] (retrieve-and-apply before reasoning from scratch).

## The model-scale dimension

Capability also varies sharply *by model scale*, which matters because a holding must be
both authored and applied by some specific model. [[slater-llm-architectural-erosion-2025|Slater
(2025)]] found GPT-5.1 produced **0%** architectural violations while Llama-3 8B produced
**80%**; [[vo-slm-reasoning-depth-2026|Vo et al. (2026)]] found a reasoning gap appears
around **3B parameters**. So "can an agent apply a holding reliably?" has a capability floor —
relevant to [[validating-holdings-with-agents]] and [[decision-fitness-function]].

## Relationships

- Aggregates [[scale-prbench-legal-2025]], [[han-courtreasoner-2025]],
  [[dhar-can-llms-generate-add-2024]], [[anthropic-fable-5-mythos-5-2026]],
  [[slater-llm-architectural-erosion-2025]], and [[vo-slm-reasoning-depth-2026]].
- Motivates [[holding-quality]], the [[agent-reasoning-loop]], and
  [[validating-holdings-with-agents]].
- Feeds the model-quality threads in [[open-questions]].

## Open questions

- Will a future frontier model close the **auditability** gap, or is transparent reasoning
  a separate axis from answer accuracy that scale does not fix on its own?
- What would a PRBench-style score for a holdings-anchored agent look like versus the same
  model reasoning free-form?
