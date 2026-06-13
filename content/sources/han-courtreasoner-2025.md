---
title: "Han et al. — CourtReasoner: Can LLM Agents Reason Like Judges? (2025)"
tags:
  - source
---

## Citation

Sophia Simeng Han, Yoshiki Takashima, Shannon Zejiang Shen, Chen Liu, Yixin Liu,
Roque K. Thuo, Sonia Knowlton, Ruzica Piskac, Scott J. Shapiro, and Arman Cohan. 2025.
*CourtReasoner: Can LLM Agents Reason Like Judges?* In Proceedings of EMNLP 2025, pages
35291–35306. ACL. <https://aclanthology.org/2025.emnlp-main.1787/>

## One-line takeaway

On an expert-annotated benchmark for drafting judicial reasoning, frontier models fail
substantially — **>60% of outputs contain invalid arguments** and **>53% produce
irrelevant citations** — showing that constructing sound legal reasoning, not just
answering, remains far below human level.

## Summary

- Expert-annotated benchmark for **judicial reasoning** (generating the analysis section of
  a U.S. court opinion), not Q/A.
- Tests an agent's ability to **argue both sides** of a dispute — goal-oriented reasoning.
- Frontier-model results: **>60% invalid arguments**, **>53% irrelevant citations.**
- Adds a **meta-evaluation** track: how good are LLMs at *evaluating* legal reasoning.
- Authors include legal scholars (Scott J. Shapiro, Ruzica Piskac) alongside NLP
  researchers.

## What it contributes to the thesis

CourtReasoner is the legal-reasoning analogue of the [[agent-reasoning-loop]] failure
modes: an agent constructing reasoning from authorities, mis-citing precedent, and
producing unsound arguments. The "argue both ways" framing maps onto broad-vs-narrow
[[holding-vs-dicta|holding readings]] and [[distinguishing]]. Its failure rates are the
strongest negative datapoint in the [[reasoning-quality-trend]], and the
**meta-evaluation** track bears on whether an agent can *grade* reasoning — the self-check
question raised in [[holding-quality]].

## Pages it touched

- [[reasoning-quality-trend]] · [[agent-reasoning-loop]] · [[holding-vs-dicta]] ·
  [[distinguishing]] · [[holding-quality]]
