---
title: Catalog
tags:
  - wiki/meta
---

The navigable index of every page in the wiki. The agent reads this first when
answering a query, then drills into the relevant pages. Updated on every ingest. See
`AGENTS.md` for conventions.

## Overview

- [[index|Stare Decisis for Agents]] — the central thesis (homepage).

## Concepts

- [[holding|Holding]] — the portable, reusable decision rule. The core abstraction.
- [[stare-decisis|Stare decisis]] — the discipline of applying prior holdings.
- [[precedent|Precedent]] — a prior holding seen from a new case.
- [[decision-record|Decision record]] — the artifact that carries a holding.
- [[architectural-decision-record|Architectural Decision Record (ADR)]] — the practice extended.
- [[decision-triage|Decision triage]] — which decisions are worth capturing, and worth a holding.
- [[precedent-coverage|Precedent coverage]] — consistency is bounded by how much of the decision space is recorded.
- [[coverage-gap-prompt|Coverage-gap prompting]] — an empty retrieval is a signal to record a new decision.
- [[holding-quality|Holding quality]] — what makes a holding durable and usable.
- [[holding-vs-dicta|Holding vs. dicta]] — only the necessary rule binds; commentary does not.
- [[context-matching|Context matching]] — deciding "sufficiently similar".
- [[following|Following]] — applying a prior holding, with a citation; not every record makes a new rule.
- [[distinguishing|Distinguishing]] — declining to apply a holding here.
- [[overruling|Overruling]] — retiring or amending a holding.
- [[binding-vs-persuasive-precedent|Binding vs. persuasive precedent]] — tiers of authority.
- [[policy-vs-directive|Policy vs. directive]] — autonomy makes bounding agent output a matter of policy, not directives.
- [[escalation-and-oversight|Escalation and human oversight]] — the boundary where the agent stops deciding and routes to a human; oversight graded to autonomy.
- [[decision-fitness-function|Decision fitness function]] — enforcing a holding, not just recording it.
- [[holding-activation|Holding activation]] — putting a holding in front of agents via AGENTS.md and scoped review rules.
- [[ai-architectural-overconfidence|AI architectural overconfidence]] — plausible-but-wrong agent output.

## Synthesis

- [[agent-reasoning-loop|The agent reasoning loop]] — the retrieve-and-apply policy.
- [[validating-holdings-with-agents|Validating holdings with agents]] — the enforcement half of the thesis.
- [[reasoning-quality-trend|The reasoning-quality trend]] — how fast LLM reasoning is improving, and the auditability gap.
- [[holding-schema|Holding schema]] — a draft data representation of a holding.
- [[open-questions|Open questions]] — unresolved threads and prior work to ingest.

## Sources

- [[karpathy-llm-wiki|Karpathy — LLM Wiki]] — the method this wiki is built on.
- [[nygard-adr-2011|Nygard — Documenting Architecture Decisions (2011)]] — origin of the ADR.
- [[madr|MADR — Markdown Architectural Decision Records]] — a template to extend.
- [[zimmermann-any-decision-records-2021|Zimmermann — ADR = Any Decision Record? (2021)]] — architecture is just one decision type.
- [[lawschooltoolbox-holding-dicta|Law School Toolbox — Holding vs. Dicta]] — the necessity test for what binds.
- [[dhar-can-llms-generate-add-2024|Dhar et al. — Can LLMs Generate Architectural Design Decisions? (2024)]] — LLMs authoring decisions from context.
- [[han-courtreasoner-2025|Han et al. — CourtReasoner (2025)]] — frontier models fail at judicial reasoning.
- [[scale-prbench-legal-2025|PRBench — Professional Reasoning Benchmark (Legal)]] — expert legal reasoning; the generational climb.
- [[anthropic-fable-5-mythos-5-2026|Anthropic — Claude Fable 5 & Mythos 5 (2026)]] — the current frontier reference point.
- [[lii-stare-decisis|LII (Wex) — Stare Decisis]] — the authoritative legal definition.
- [[lii-precedent|LII (Wex) — Precedent]] — facts/issues must match; explicitly-considered issues only.
- [[legalclarity-stare-decisis|LegalClarity — Stare Decisis & Precedent]] — the full mechanics.
- [[legalclarity-holding|LegalClarity — The Meaning of a Holding]] — validity and scope of a holding.
- [[legalclarity-precedent-types|LegalClarity — Precedent: Definition and Types]] — "reasoning that travels."
- [[azure-waf-adr|Azure WAF — Maintain an ADR]] — significance filter, confidence level, append-only.
- [[konishi-adr-operations|Konishi — ADR Templates and Operations]] — why ADRs fail operationally.
- [[joelparkerhenderson-adr-examples|Joel Parker Henderson — ADR Examples]] — fitness functions; mutability.
- [[mcilreavy-adrs-write-and-read|McIlreavy — ADRs People Actually Read]] — context, not conclusions.
- [[su-llm-adr-violations-2026|Su et al. — LLMs Detecting ADR Violations (2026)]] — compliance easy, violations hard.
- [[jsanca-engineering-failure-records|Jsanca — Engineering Failure Records]] — capture failures, not just wins.
- [[zimmermann-adm-fallacies-2025|Zimmermann — Seven ADM Fallacies (2025)]] — biases incl. AI über-confidence.
- [[slater-llm-architectural-erosion-2025|Slater — Technical Debt in LLM Architectures (2025)]] — GPT-5.1 0% vs Llama-3 80%.
- [[vo-slm-reasoning-depth-2026|Vo et al. — Reasoning Depth of Small LMs (2026)]] — the ~3B reasoning threshold.
- [[michalsons-policy-hierarchy-2025|Michalsons — Policy, Procedure, Standard, Guideline (2025)]] — the enforcement hierarchy; mandatory vs. voluntary.
- [[holbreich-adr-method-2025|Holbreich — ADRs: A Tool for Experienced Engineers (2025)]] — blind acceptance/change; the Advice Process.
- [[eu-ai-act-article-14-2024|EU AI Act — Article 14: Human Oversight (2024)]] — the disregard/override/reverse/stop surface; oversight graded to autonomy.
- [[bainbridge-ironies-of-automation-1983|Bainbridge — Ironies of Automation (1983)]] — the paradox of automation; out-of-the-loop takeover failure.

## Entities

- [[andrej-karpathy|Andrej Karpathy]]
- [[michael-nygard|Michael Nygard]]
- [[olaf-zimmermann|Olaf Zimmermann]]
- [[joel-parker-henderson|Joel Parker Henderson]]

## Meta

- [[log|Log]] — chronological record of ingests, queries, and lints.
