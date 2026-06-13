---
source_url: https://aclanthology.org/2025.emnlp-main.1787/
pdf_url: https://aclanthology.org/2025.emnlp-main.1787.pdf
captured: 2026-06-12
publisher: Association for Computational Linguistics (EMNLP 2025)
title: "CourtReasoner: Can LLM Agents Reason Like Judges?"
note: "Captured from the ACL Anthology abstract + metadata page; the PDF body did not extract. Abstract quoted verbatim; deeper claims should be verified against the PDF."
---

# CourtReasoner: Can LLM Agents Reason Like Judges?

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://aclanthology.org/2025.emnlp-main.1787/> · PDF:
> <https://aclanthology.org/2025.emnlp-main.1787.pdf>. EMNLP 2025, pages 35291–35306,
> Suzhou, China. DOI 10.18653/v1/2025.emnlp-main.1787. CC BY 4.0.

## Citation

Sophia Simeng Han, Yoshiki Takashima, Shannon Zejiang Shen, Chen Liu, Yixin Liu,
Roque K. Thuo, Sonia Knowlton, Ruzica Piskac, Scott J. Shapiro, and Arman Cohan. 2025.
*CourtReasoner: Can LLM Agents Reason Like Judges?* In Proceedings of the 2025 Conference
on Empirical Methods in Natural Language Processing (EMNLP), pages 35291–35306. ACL.

## Abstract (verbatim)

"LLMs are increasingly applied in the legal domain in tasks such as summarizing legal
texts and providing basic legal advice. Yet, their capacity to draft full judicial
analyses in U.S. court opinions is still largely uncharted, such as generating entire
judicial reasoning sections in U.S. court decisions, remain under-explored. Given the
continued adoption of LLMs and the significance of law to society at large, measurement
of LLM's legal reasoning capabilities is a pressing task. We propose **CourtReasoner**, a
novel expert-annotated judicial reasoning benchmark for evaluating LLM agents'
capabilities in complex legal reasoning. Sourcing U.S. court opinions, we construct
benchmarks that measure the LLMs ability to construct goal-oriented legal reasoning.
CourtReasoner measured the agent's ability to **argue both ways** in a legal dispute,
rather than simple Q/A. Our results show that **more than 60% of frontier model outputs
contain invalid arguments** and **more than 53% of frontier model produced irrelevant
citations** when conducting complex legal reasoning. We also introduce a
**meta-evaluation benchmark** to provide insights into the capabilities of LLMs as
evaluators of legal reasoning. We will release our data, code and full annotation
guidelines publicly for future research."

## Key points

- Expert-annotated benchmark for **judicial reasoning** (generating the analysis section
  of a U.S. court opinion), not Q/A.
- Tests an agent's ability to **argue both sides** of a dispute — goal-oriented reasoning.
- Frontier models fail substantially: **>60% invalid arguments**, **>53% irrelevant
  citations**.
- Adds a **meta-evaluation** track: how good are LLMs at *evaluating* legal reasoning.
- Authors include legal scholars (Scott J. Shapiro, Ruzica Piskac) alongside NLP
  researchers.

## Note for this wiki

This is the legal-reasoning analogue of the [[agent-reasoning-loop]] failure modes: an
agent constructing reasoning from authorities, mis-citing precedent, and producing
unsound arguments. The "argue both ways" framing maps onto broad-vs-narrow holding
readings and [[distinguishing]]. The headline failure rates reinforce the model-quality
thread (human-level legal reasoning is not yet reached).
