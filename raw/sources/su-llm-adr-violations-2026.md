---
source_url: https://arxiv.org/html/2602.07609v1
captured: 2026-06-12
publisher: arXiv (cs.SE) — Su, Bakhtin, Ahmad, Esposito, Lenarduzzi, Taibi
title: "Evaluating LLMs for Detecting Architectural Decision Violations (2026)"
---

# Evaluating Large Language Models for Detecting Architectural Decision Violations

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://arxiv.org/html/2602.07609v1> arXiv:2602.07609v1 [cs.SE], 07 Feb 2026. CC BY 4.0.

## What it did

Empirically tested whether LLMs can detect when source code **violates** an architectural
decision recorded in an ADR. Analyzed **980 ADRs across 109 GitHub repositories** with a
multi-model pipeline: one LLM (Marco-o1, a reasoning model) screens each decision for
compliance; three other LLMs (Mistral-Nemo, Qwen3, Llama-3.1) independently validate the
reasoning. RAG (FAISS + MiniLM embeddings) retrieved the top-k relevant code snippets per
ADR. Each decision was labeled **Compliant (C)**, **Not Compliant (NC)**, or **Code is
Insufficient to Answer (CIA)**. 305 cases were human-validated as ground truth.

## Findings

- **Substantial inter-model agreement** (Fleiss' κ = 0.724; observed agreement 83%).
- **Accuracy >90%** for the strongest models (Marco-o1 0.911, Qwen3 0.904) on the validated
  sample.
- Performance is **best on Compliant, moderate on Not Compliant, worst on CIA.** Confirming
  alignment is far easier than detecting a violation, which is easier than recognizing the
  decision can't be judged from code at all.
- **Where LLMs fail (by ADR type):** infrastructure/deployment-specific (42%),
  principle-driven/intent-oriented (26%), system/module interaction (17%),
  logic/condition-intensive (10%), context-dependent (4%).
- **Why they fail (error types):** semantic/logical misinterpretation (45%), inability to
  infer implicit/missing context (28%), insufficient domain/technical knowledge (18%),
  overgeneralization/unsupported inference (9%).

## Conclusions

"LLMs can meaningfully support validation of architectural decision compliance; however,
they are not yet replacing human expertise for decisions not focused on code." Best used in
**hybrid, human-in-the-loop workflows** as a "second reader." Authors recommend
**standardizing ADR formats** to reduce ambiguity, and combining static analysis with LLM
reasoning. Retrieval quality matters more than further prompt refinement. Model choice
matters: reasoning-tuned models (Marco-o1, Qwen3) align better with architectural reasoning.
