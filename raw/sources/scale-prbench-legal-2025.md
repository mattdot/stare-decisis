---
source_url: https://labs.scale.com/leaderboard/prbench-legal
paper_url: https://scale.com/research/prbench
captured: 2026-06-12
publisher: Scale AI (Scale Labs)
title: "PRBench — Professional Reasoning Benchmark (Legal)"
---

# PRBench Legal — Scale Labs leaderboard

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://labs.scale.com/leaderboard/prbench-legal>. Paper:
> <https://scale.com/research/prbench>. Scores below are the full-legal leaderboard as
> captured 2026-06-12 and will change as the board updates.

## What it is

PRBench is "the first benchmark to evaluate LLMs on high-stakes professional reasoning in
Finance and Law," co-designed with **182 domain experts** (JDs for law; CFAs/Masters/6+ yrs
for finance). 1,100 tasks (600 finance, 500 legal); ~30% multi-turn; 114 countries, 47 US
jurisdictions. Each task has an expert rubric of 10–30 weighted criteria scored −10..+10,
penalizing harmful/incorrect advice. A **hard subset** (550) targets frontier models.

## Method

LLM judge (o4-mini) scores responses against each rubric criterion; final weighted score
clipped 0–1. Rubric validity: 93.9% expert agreement. Judge–human agreement (IRA): 80.2%,
≈ the 79.6% human–human agreement. 11 rubric categories incl. Legal Accuracy, Process
Transparency & Auditability, Risk & Ethical Disclosure.

## Key results

- **Hard subset — even top models fail to breach 0.40.** Legal (Hard): GPT-5 Pro 0.37,
  GPT-5 0.36, o3 (High) 0.35.
- **Systematic weaknesses across all models:** Process Transparency & Auditability,
  Handling Uncertainty, domain-specific diligence.
- **Key finding (verbatim):** "Models frequently reach correct conclusions through
  incomplete or opaque reasoning processes, significantly reducing their practical
  reliability in professional settings where the reasoning path matters as much as the
  answer."
- Tools: web search helps some models, hurts those that over-rely on it instead of judgment.

## Full Legal leaderboard (captured scores; higher = better)

| Model | Legal |
|-------|-------|
| Muse Spark (NEW) | 52.29 ± 0.06 |
| claude-opus-4-6 (Non-Thinking) | 52.27 ± 0.66 |
| gpt-5-pro | 49.89 ± 0.36 |
| o3-pro | 49.67 ± 0.50 |
| gpt-5.1-thinking | 49.33 ± 0.38 |
| gpt-5 | 48.96 ± 0.03 |
| o3 | 48.57 ± 0.54 |
| gpt-5.2-pro-2025-12-11 | 45.44 ± 0.25 |
| gpt-5.4 (High) | 44.35 ± 0.28 |
| claude-opus-4-5-thinking | 44.21 ± 0.34 |
| gemini-3.1-pro | 44.02 ± 1.12 |
| kimi-k2.5 | 43.83 ± 0.18 |
| gemini-2.5-pro | 41.43 ± 0.20 |
| gemini-2.5-flash | 41.02 ± 0.61 |
| claude-sonnet-4-5 | 40.84 ± 0.40 |
| gemini-3-pro-preview | 40.60 ± 0.28 |
| o4-mini | 38.11 ± 0.69 |
| deepseek-v3p1 | 37.62 ± 0.64 |
| deepseek-r1-0528 | 36.61 ± 0.68 |
| gpt-4.1 | 36.48 ± 0.05 |
| claude-opus-4-1 | 34.00 ± 2.54 |
| gpt-4.1-mini | 30.38 ± 0.55 |
| llama4-maverick-instruct-basic | 24.84 ± 0.90 |

(Selected rows; the live board carries more entries and confidence-interval ranks. Claude
Fable 5 / Mythos 5 were **not** on the board as captured.)

## Note for this wiki

PRBench is the most rigorous legal-reasoning evidence in the wiki: expert-built rubrics,
validated judge, real consequential questions. Its central finding — correct answers via
**opaque reasoning paths** — is a near-direct argument for the [[index|thesis]]: anchoring an
agent to explicit, auditable [[holding|holdings]] supplies the transparent reasoning path
these models lack. Corroborates [[han-courtreasoner-2025|CourtReasoner]].
