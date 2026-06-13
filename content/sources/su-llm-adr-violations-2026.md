---
title: "Su et al. — Evaluating LLMs for Detecting Architectural Decision Violations (2026)"
tags:
  - source
---

## Citation

Ruoyu Su, Alexander Bakhtin, Noman Ahmad, Matteo Esposito, Valentina Lenarduzzi, Davide
Taibi. 2026. *Evaluating Large Language Models for Detecting Architectural Decision
Violations.* arXiv:2602.07609 [cs.SE], 7 Feb 2026. <https://arxiv.org/abs/2602.07609>

## One-line takeaway

LLMs can check whether code **complies** with an ADR (>90% accuracy), but are far weaker at
detecting **violations** and weakest at recognizing when the code is **insufficient** to
judge — and the study used only small open models, leaving model scale an untested
confound.

## Summary

- 980 ADRs across 109 GitHub repos; RAG retrieves top-k code; a reasoning model (Marco-o1)
  screens, three others validate. Labels: Compliant / Not Compliant / Code-Insufficient
  (CIA). 305 human-validated.
- Strong agreement (Fleiss' κ = 0.724); best accuracy ~0.91. **Accuracy ordering: Compliant
  > Not Compliant > CIA.**
- Hardest ADR types: infra/deployment (42% of failures), principle/intent (26%),
  module-interaction (17%). Error types: semantic misinterpretation (45%), can't-infer
  implicit context (28%).
- Models used were all **small open weights** (7–14B); no GPT/Claude/Gemini frontier or
  reasoning models. Reasoning-tuned models aligned better — a hint that capability tier
  matters.
- Conclusion: useful as a human-in-the-loop "second reader," not a replacement; standardize
  ADR formats; combine with static analysis.

## What it contributes to the thesis

This is the **enforcement** side of the model: can an agent detect when code violates a
[[holding]]? "Confirming compliance is easy; detecting a violation is hard; knowing the rule
can't be judged from code is hardest" is a direct finding for [[decision-fitness-function]]
and the [[validating-holdings-with-agents]] synthesis. The "implicit/missing context"
failure mode is the auditability/grounding limit also seen in the
[[reasoning-quality-trend]]; the small-model-only design is why the
[[slater-llm-architectural-erosion-2025|Slater]] and [[vo-slm-reasoning-depth-2026|Vo]]
scale results matter.

## Pages it touched

- [[decision-fitness-function]] · [[validating-holdings-with-agents]] ·
  [[machine-usable-reasoning-primitive]] · [[holding-quality]] · [[reasoning-quality-trend]] ·
  [[context-matching]]
