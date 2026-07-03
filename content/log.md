---
title: Log
tags:
  - wiki/meta
---

Append-only, chronological record of what happened in the wiki and when. Each entry
starts with a consistent prefix so the log stays greppable
(`grep "^## \[" log.md`). See `AGENTS.md` for the format.

## [2026-06-12] init | Wiki bootstrapped from the holdings + stare decisis thesis

- Established the [[karpathy-llm-wiki|LLM Wiki]] structure: `raw/` → `content/` → `AGENTS.md`.
- Migrated the original thesis into the [[index|overview]].
- Seeded 11 concept pages, 3 synthesis pages, 3 sources, 2 entities.
- Created the [[catalog]] and this log.
- Configured Quartz v5 (`quartz.config.yaml`), title "Stare Decisis for Agents".

## [2026-06-12] ingest | Zimmermann — ADR = Any Decision Record? (2021)

- Saved capture to `raw/sources/zimmermann-any-decision-records-2021.md`.
- New source page [[zimmermann-any-decision-records-2021]] and entity [[olaf-zimmermann]].
- New concept [[decision-triage]] (architectural significance test as a triage rubric).
- Landed "architecture is just one decision type" in [[decision-record]]; integrated into
  [[architectural-decision-record]], [[holding-quality]], and [[open-questions]].
- Corrected [[madr]]: acronym is now "Markdown **Any** Decision Record" (v3.0.0).

## [2026-06-12] ingest | Law School Toolbox — Holding vs. Dicta

- Saved capture to `raw/sources/lawschooltoolbox-holding-dicta.md`.
- New source page [[lawschooltoolbox-holding-dicta]].
- New concept [[holding-vs-dicta]] (necessity test; broad vs. narrow holdings).
- Integrated into [[holding]], [[holding-quality]], [[precedent]], and [[open-questions]].

## [2026-06-12] ingest | Dhar et al. — Can LLMs Generate Architectural Design Decisions? (2024)

- Saved capture to `raw/sources/dhar-can-llms-generate-add-2024.md`.
- New source page [[dhar-can-llms-generate-add-2024]].
- Integrated the agent-authoring thread into [[agent-reasoning-loop]] (step 6),
  [[machine-usable-reasoning-primitive]], [[holding]], [[holding-quality]], and a new
  "Agent-authored decisions" thread in [[open-questions]].

## [2026-06-12] ingest | Han et al. — CourtReasoner: Can LLM Agents Reason Like Judges? (2025)

- Saved capture to `raw/sources/han-courtreasoner-2025.md`.
- New source page [[han-courtreasoner-2025]] (judicial reasoning; >60% invalid arguments).

## [2026-06-12] ingest | PRBench — Professional Reasoning Benchmark (Legal)

- Saved capture to `raw/sources/scale-prbench-legal-2025.md`.
- New source page [[scale-prbench-legal-2025]]; excluded the unattributable "Muse Spark"
  entry from the published table.
- New synthesis [[reasoning-quality-trend]] (the generational climb + the auditability gap).
- Added an auditability open question to [[holding-quality]] and a trend thread to
  [[open-questions]]; linked from [[agent-reasoning-loop]].

## [2026-06-12] ingest | Anthropic — Claude Fable 5 & Mythos 5 (2026)

- Saved capture to `raw/sources/anthropic-fable-5-mythos-5-2026.md`.
- New source page [[anthropic-fable-5-mythos-5-2026]] (current frontier; legal score not
  published — placed qualitatively in [[reasoning-quality-trend]]).

## [2026-06-12] ingest | Legal foundations batch (LII + LegalClarity, 5 sources)

- Wrote source pages from existing raw captures: [[lii-stare-decisis]], [[lii-precedent]],
  [[legalclarity-stare-decisis]], [[legalclarity-holding]], [[legalclarity-precedent-types]].
- Backfilled citations into the legal concept pages that were unsourced: [[stare-decisis]],
  [[overruling]], [[binding-vs-persuasive-precedent]], [[distinguishing]].

## [2026-06-12] ingest | ADR practice + LLM-validation batch (7 sources)

- Wrote source pages from existing raw captures: [[azure-waf-adr]], [[konishi-adr-operations]],
  [[joelparkerhenderson-adr-examples]], [[mcilreavy-adrs-write-and-read]],
  [[su-llm-adr-violations-2026]], [[jsanca-engineering-failure-records]],
  [[zimmermann-adm-fallacies-2025]].
- New concepts [[decision-fitness-function]] and [[ai-architectural-overconfidence]]; new
  synthesis [[validating-holdings-with-agents]]; new entity [[joel-parker-henderson]].
- Landed the **immutability vs. mutability** contradiction as an open question (append-only
  vs. living document); added enforcement/validation and review-due-date threads to
  [[open-questions]]. Integrated into [[architectural-decision-record]], [[decision-record]],
  [[overruling]], and [[olaf-zimmermann]].

## [2026-06-12] ingest | Model-scale papers (Slater 2025, Vo et al. 2026)

- Captured to `raw/` and wrote source pages [[slater-llm-architectural-erosion-2025]]
  (GPT-5.1 0% vs Llama-3 8B 80% architectural violations) and [[vo-slm-reasoning-depth-2026]]
  (reasoning gap at ~3B params).
- Added a model-scale dimension to [[reasoning-quality-trend]].

## [2026-06-12] concept | Following — decisions cite prior holdings

- New concept [[following]]: applying a prior holding with a citation; the positive
  complement to [[distinguishing]] and [[overruling]].
- Landed "not every decision record establishes a new holding" (holding-creating vs.
  holding-applying) in [[decision-record]] and [[following]].
- Added Following to the homepage legal-mapping table; wired into [[stare-decisis]],
  [[distinguishing]], [[holding]], and the [[agent-reasoning-loop]] (record the citation).

## [2026-06-12] concept | Holding activation — getting holdings in front of agents

- New concept [[holding-activation]]: holdings (or links) preloaded into `AGENTS.md` so
  coding agents apply them and review agents enforce them; scoped instructions for
  editing/reviewing decision records; the holding as a section in the deciding record.
- Answers the retrieval gap (a missed holding fails open) and the record-format open
  question (holding as a first-class in-place section).
- Wired into [[decision-record]], the [[agent-reasoning-loop]] retrieval step,
  [[open-questions]] (Representation), and the [[catalog]].

## [2026-06-12] concept | Precedent coverage — consistency scales with recording

- New concept [[precedent-coverage]]: stare-decisis consistency only holds where a holding
  exists; sparse recording leaves gaps where the agent silently free-reasons. Recording
  more decisions is how the precedent space gets filled.
- Framed the tension with [[decision-triage]] as two failure directions (under-recording =
  sparse coverage; over-recording = noise); triage is a worth filter, not a volume cap.
- Wired into [[decision-triage]], [[holding-activation]], [[open-questions]]
  (counterarguments), and the [[catalog]].

## [2026-06-12] concept | Coverage-gap prompting — empty retrieval as a record signal

- New concept [[coverage-gap-prompt]]: when an agent finds no applicable holding for a
  novel, consequential question, that empty retrieval is a signal to prompt the user to
  capture a [[decision-record]]. Makes the system self-extending; turns gaps into a
  recording backlog.
- Agent suggests, human approves (keeps the [[decision-triage]] worth filter intact);
  fire-threshold by novelty / consequence / recurrence left as an open question.
- Wired into the [[agent-reasoning-loop]] (step 6), [[precedent-coverage]],
  [[holding-activation]], [[open-questions]], and the [[catalog]].

## [2026-06-12] refine | Following has a lighter register — cite holdings in code comments

- Added "Citation can be lighter than a record" to [[following]]: a routine application is
  below the [[decision-triage]] recording threshold, so the agent implements per the holding
  and cites it in a **code comment** rather than minting a decision record.
- Landed the asymmetry: *following* a holding can be as light as a comment, but *departing*
  (distinguishing/overruling) always earns a record.
- Reworked the [[index]] worked example (step 4 now a no-record code-comment following; step
  5 reframed as a record-worthy departure) and the lifecycle Following bullet.
- New open question in [[following]]: code-comment citations are invisible to the citation
  graph, so propagating an overruling may require scanning code, not just records.

## [2026-06-13] concept | Policy vs. directive — bounding autonomous agent output

- New concept [[policy-vs-directive]]: as agents act without a human in the loop on each
  decision, bounding their output has to be standing *policy* (a conditional, generalizing
  [[holding]]) rather than per-action *directives*. The control-side reading of the
  autonomy force already on the [[index|homepage]].
- Landed two distinctions: directives don't compose and can't be distinguished/overruled;
  policy is the closed-loop form checked after the fact by the
  [[decision-fitness-function]] and review agents.
- Wired bidirectionally into [[holding]], [[machine-usable-reasoning-primitive]],
  [[decision-fitness-function]], and the [[catalog]]. Open questions: which bounds should
  stay hard directives (secrets, destructive actions), and whether policy-form changes
  agent behavior or only its reviewability.

## [2026-06-13] ingest | Michalsons — Policy, Procedure, Standard, Guideline (2025)

- Saved capture to `raw/sources/michalsons-policy-hierarchy-2025.md`; new source page
  [[michalsons-policy-hierarchy-2025]].
- Enriched [[policy-vs-directive]] from a binary into a graded enforcement hierarchy
  (policy/procedure/standard/guideline → holding/following/fitness-function/dicta), plus
  Eisen's decision→statement→instrument mapping onto decision→holding→record.
- Linked the mandatory/voluntary axis to [[binding-vs-persuasive-precedent]]. Corroborates;
  no contradiction.

## [2026-06-13] ingest | Holbreich — ADRs: A Tool for Experienced Engineers (2025)

- Saved capture to `raw/sources/holbreich-adr-method-2025.md`; new source page
  [[holbreich-adr-method-2025]].
- Landed [[michael-nygard|Nygard's]] "blind acceptance vs. blind change" framing as the
  stare-decisis problem at ADRs' origin: integrated into [[following]] (blind following) and
  [[overruling]] (blind reversal), plus [[decision-record]] and the [[michael-nygard]] entity.
- Recorded Harmel-Law's **Advice Process** as a *partial mitigation* of the
  "authority is self-asserted" limit (non-binding adversarial input: mandatory recorded
  consultation of the affected and dissenting experts, no consensus, no veto). Integrated
  into [[validating-holdings-with-agents]] and the [[open-questions]] authority bullet.

## [2026-06-13] ingest | Escalation sources — EU AI Act Art. 14 + Bainbridge (1983)

- Saved captures to `raw/sources/eu-ai-act-article-14-2024.md` and
  `raw/sources/bainbridge-ironies-of-automation-1983.md`; new source pages
  [[eu-ai-act-article-14-2024]] and [[bainbridge-ironies-of-automation-1983]] (the latter a
  secondary summary with the canonical citation, primary being paywalled).
- New concept [[escalation-and-oversight]]: the boundary where the agent stops deciding
  autonomously and routes to a human, triggered by no coverage / low-confidence match / high
  stakes. Art. 14 supplies the disregard/override/reverse/stop surface and oversight graded
  to autonomy; Bainbridge supplies the paradox of automation and the automation-bias caution
  against rubber-stamp review.
- Wired bidirectionally into [[coverage-gap-prompt]], [[decision-triage]],
  [[ai-architectural-overconfidence]], [[validating-holdings-with-agents]],
  [[policy-vs-directive]], and the [[catalog]].

## [2026-06-13] merge | Machine-usable reasoning primitive → Holding

- Folded the MURP concept into [[holding]] as redundant: its two distinctive ideas
  (**anchoring** in a vetted rule, **extension** of a principle to undecided questions) now
  live in holding's "What makes a holding usable by an agent" section, and its open question
  about minimal machine-applicable structure moved to holding's open questions.
- Rewired all backlinks to [[holding]]: [[agent-reasoning-loop]], [[holding-schema]],
  [[following]], [[joel-parker-henderson]], [[joelparkerhenderson-adr-examples]],
  [[dhar-can-llms-generate-add-2024]]; removed the MURP entry from the [[catalog]].
- Deleted `content/concepts/machine-usable-reasoning-primitive.md`. No sources lost (its
  Karpathy and Dhar citations were already on holding).

## [2026-07-01] revise | Authority = ratification; agents propose, humans decide

- Prompted by an external PR-style critique (statutes + case law; "humans create precedent").
  Adopted the sharper axis: **propose → ratify**, not human-vs-agent authorship. A proposal
  may be drafted by a human, an agent, or both; it becomes precedent only when reviewers
  **ratify** it. Authority comes from ratification, not authorship.
- Reframed [[index]]'s "Authority is self-asserted" limit → "authority comes from
  ratification, not authorship" (residual limit kept: reviewers aren't neutral, no appeal).
- [[agent-reasoning-loop]] + [[index]] "How agents apply it": *apply/follow* stays autonomous;
  minting, [[distinguishing|distinguishing]], or [[overruling|overruling]] a holding becomes a
  **proposal routed to human ratification**. Worked-example step 5 now proposes-then-ratifies.
- [[escalation-and-oversight]]: added a fourth escalation trigger — **minting or changing
  precedent** (even inside covered space) — gated on human ratification.
- Reconciled the old "self-asserted / authorship matches" wording in [[decision-record]],
  [[open-questions]], [[validating-holdings-with-agents]], and [[holbreich-adr-method-2025]]
  to the ratified-but-not-neutral framing. No new pages; catalog unchanged.
- Codification + precedent: made explicit that agents don't reason from decision records
  alone — `AGENTS.md` also carries the org's codified **policies and standards**, and the
  precedent/holdings layer sits *beside* that codified layer. Added to [[index]] ("How agents
  apply it"), [[holding-activation]], and [[agent-reasoning-loop]] step 2.