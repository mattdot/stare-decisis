---
title: "PRBench — Professional Reasoning Benchmark (Legal)"
tags:
  - source
---

## Citation

Scale AI (Scale Labs). *PRBench — Professional Reasoning Benchmark (Legal).*
Leaderboard: <https://labs.scale.com/leaderboard/prbench-legal>. Research:
<https://scale.com/research/prbench>. Scores captured 2026-06-12.

## One-line takeaway

On the first expert-built benchmark for real legal reasoning, model scores climb steadily
across generations — from the GPT-4.1 / o4-mini tier (~36–38) to the current frontier
(~49–52) — yet even the best still fail to breach 0.40 on the hard subset and reach right
answers through opaque reasoning.

## Summary

- **What:** 500 legal tasks (1,100 total with finance), co-designed with **182 domain
  experts** (JDs for law). Expert rubrics of 10–30 weighted criteria (−10..+10); ~30%
  multi-turn; 47 US jurisdictions. A **hard subset** targets frontier models.
- **Judge:** o4-mini scores responses against each rubric criterion (final score clipped
  0–1). Rubric validity 93.9%; judge–human agreement 80.2% (≈ the 79.6% human–human).
- **Generational climb (full legal board, attributable models):**

  | Era | Model | Legal |
  |-----|-------|-------|
  | "4.1 / o4" tier | gpt-4.1 | 36.48 |
  | | deepseek-r1-0528 | 36.61 |
  | | o4-mini | 38.11 |
  | mid frontier | gemini-2.5-pro | 41.43 |
  | | claude-opus-4-5-thinking | 44.21 |
  | current frontier | o3-pro | 49.67 |
  | | gpt-5-pro | 49.89 |
  | | claude-opus-4-6 (Non-Thinking) | 52.27 |

- **Ceiling:** "Even top models fail to breach a 0.40 score" on the hard subset (legal
  best: GPT-5 Pro 0.37). Systematic weaknesses: **Process Transparency & Auditability**,
  **Handling Uncertainty**, domain diligence.
- **Headline finding (verbatim):** "Models frequently reach correct conclusions through
  incomplete or opaque reasoning processes, significantly reducing their practical
  reliability in professional settings where the reasoning path matters as much as the
  answer."

## What it contributes to the thesis

This is the most rigorous legal-reasoning evidence in the wiki, and it anchors the
[[reasoning-quality-trend]]: a real, measured climb in capability generation over
generation. But its central weakness — right answers via an **opaque reasoning path** —
is close to a direct argument for the [[index|thesis]]. Anchoring an agent to explicit,
auditable [[holding|holdings]] supplies the transparent, inspectable reasoning path these
models lack when reasoning free-form. It corroborates [[han-courtreasoner-2025|CourtReasoner]]
and sharpens [[holding-quality]] (auditability as a property worth designing for).

## Pages it touched

- [[reasoning-quality-trend]] · [[han-courtreasoner-2025]] · [[holding-quality]] ·
  [[agent-reasoning-loop]] · [[index]]
