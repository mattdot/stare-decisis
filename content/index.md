---
title: Stare Decisis for Agents
tags:
  - wiki/overview
---

## The central thesis

Engineering [[decision-record|decision records]] should not merely document *what* was
decided; they should encode the reusable rules — **[[holding|holdings]]** — that govern
*how* future decisions get made. When records carry explicit holdings, and when humans and
agents apply those holdings through a **[[stare-decisis|stare decisis]]** discipline,
decision-making becomes more consistent, more scalable, and more auditable. This reframes
the decision record from a historical artifact into the working memory of an engineering
team's judgment.

The shift is small to state and large in consequence. A record that says *"we chose Kafka"*
documents an outcome. A record that also says *"for systems needing high-throughput
streaming with replay, prefer a log-based platform over a queue when operational complexity
is acceptable"* carries a **rule the next team can apply** — and that an agent can retrieve,
test against its situation, and either follow or set aside with a reason. The first is a
fact about the past. The second is a tool for the future.

> **In one line:** decision records should encode the reusable rules (holdings) that guide
> future decisions, and agents should apply those rules through a stare decisis model.

## Why this, why now

Three forces make this worth building out now.

**Today's decision records under-deliver.** [[architectural-decision-record|ADRs]],
including formats like [[madr|MADR]], capture the decision, its context, and its rationale.
A well-written ADR does explain the *why* behind the choice it records, but that why is
bound to its own decision, written as a one-off justification rather than a rule. It rarely
lifts cleanly onto the next, similar decision, and the reasoning often can't be recovered
from the code at all. Teams accumulate a *library of decisions* but not a *system for
deciding*: the reusable rule, if it exists, is left implicit for a human or agent to
reconstruct.

**Agents are becoming autonomous deciders.** Coding agents increasingly make their own small
decisions, which pattern to use, how to shape an endpoint, whether to add a dependency,
without a human in the loop on each one. For that autonomy to be safe, those countless small
decisions have to stay consistent with the principles the rest of the engineering team
already follows. But agents are weak at exactly that: generalizing past decisions, staying
consistent across sessions and repos, and reusing reasoning instead of re-deriving it from
scratch each time. They need a way to inherit the team's standing judgment, not reinvent it
per task.

**Agent reasoning is getting faster but no more transparent.** Capability on expert
reasoning benchmarks is climbing, yet models still reach conclusions through opaque or
invalid argument paths; the gap is in *auditability*, not raw answers. As more decisions are
made this way, the need for an inspectable, reviewable basis for each one rises with it. See
[[reasoning-quality-trend]].

## Borrowing precedent from law

The opportunity is that **law already solved a structurally similar problem**: how do many
different people, deciding many different cases over decades, stay consistent with one
another? Law has spent centuries on exactly this, and its answer is **precedent**. When a court decides a case, it does two things at
once — it resolves the case, and it leaves behind a **[[holding]]**: the reusable rule the
case stands for. Later courts are expected to **[[following|follow]]** that holding when
their situation matches, under the discipline of **[[stare-decisis|stare decisis]]** — "let
the decision stand." A holding that does not fit the new situation can be
**[[distinguishing|distinguished]]**; one that turns out to be wrong can be
**[[overruling|overruled]]**. The effect is judgment that compounds: every decision both
settles a question and adds a rule the next decision can lean on.

That is the same shape as the problem engineering has now. Teams and agents make the same
kinds of decisions over and over, and want them to come out consistently without re-arguing
each one from scratch. Engineering already has the artifact law starts from — the
[[decision-record|decision record]], today's [[architectural-decision-record|ADR]] — but it
stops there. It captures *what* was decided and never extracts the reusable rule or builds a
discipline for reapplying it. Law shows what the missing half looks like: not a better
template, but the **practice of treating past decisions as precedent**. The rest of this
wiki works out how to borrow that practice.

This is a deliberate transplant, not a perfect match. An engineering holding is written by
someone with a stake in the outcome, with no opposing counsel and no appeals court — so it
carries only the authority its author and reviewers give it, where a court's holding is
contested and tested. The borrowed *structure* is what is useful here; the borrowed
*authority* is not automatic. We return to that limit in
[what it buys, and what it doesn't](#what-it-buys-and-what-it-doesnt).

## What a holding is

A **[[holding]]** is a generalized decision rule derived from a specific decision, meant to
guide future decisions in similar contexts. It is not the full reasoning narrative — it is
the *portable* version of the reasoning, the part that travels to the next case. The rest is
commentary that should not be applied as a rule.

- **Decision (point-in-time):** make the monthly-report endpoint asynchronous — return a
  job ID the client polls — instead of blocking the request until the PDF is built.
- **Holding (evergreen rule):** when a request's work can exceed a few seconds or depends on
  a slow or unreliable third party, hand back a job handle and process it asynchronously
  rather than blocking the caller — a held-open request turns a slow dependency into a
  user-facing timeout and ties up server connections.

Three properties make this work:

- **It is about a class, not an instance.** The decision is about one endpoint; the holding
  is about *every* request that is slow or dependency-bound, in any service. Holdings are not
  just for architecture — they come out of any recurring judgment: data modeling, API design,
  dependencies, operations, process. (See more
  [[holding#examples-across-decision-types|examples across decision types]].)
- **It carries a real tradeoff.** A holding is a *judgment*, not a universal law — async
  processing adds a job/status mechanism to build and run, so a fast, self-contained
  operation should stay synchronous. Because the conditions can fail, a later case can
  legitimately [[distinguishing|distinguish]] it. That is exactly what separates a holding
  from a lint rule that is simply always true.
- **It is evergreen.** The decision is dated ("on 2026-03-04 we moved report generation to a
  job queue"); the holding reads true whenever it is consulted ("when a request's work can
  exceed a few seconds…"). Keep dates, ticket numbers, and "recently/now" out of the rule.
  When a holding stops being true, it is [[overruling|overruled]] — not quietly rewritten.

A *bad* holding restates a dated decision as if it were a rule — "we use Postgres." The
holding is the portable reasoning behind it: "when we need relational integrity plus JSON
flexibility at moderate scale, prefer Postgres over a document store." Good holdings are
[[holding-quality|conditional, tradeoff-bearing, generalizable, and actionable]] by both
humans and agents.

## The lifecycle: how holdings get used and changed

A holding is not a frozen edict. Stare decisis is a *disciplined* reuse, and the discipline
lives in three operations that every prior decision invites:

- **[[following|Following]]** — the current context matches a prior holding's conditions, so
  you apply it and **cite** it. When the application is routine, that citation can live in a
  code comment with no new record at all; only a decision worth recording in its own right
  mints a record that links back to the rule. Either way the settled question stays settled.
- **[[distinguishing|Distinguishing]]** — the holding is relevant but does *not* fit this
  case, because the context differs in a way that matters. You set it aside **narrowly and
  with a reason**. The rule survives intact; it simply does not reach here. This is the
  pressure valve that keeps stare decisis from becoming blind rule-following.
- **[[overruling|Overruling]]** — the rule itself is wrong or has expired. You retire or
  amend it. Distinguishing says "the rule is fine, it just doesn't fit"; overruling says
  "the rule should change."

Distinguishing is where most of the real work happens, and it is what makes a body of
holdings coherent rather than contradictory. Consider two dependency holdings that *look*
like they conflict:

- **Holding A:** when a dependency is needed for a single trivial function under ~30 lines,
  prefer vendoring or reimplementing over adding the package — the supply-chain and upgrade
  cost outweighs the reuse.
- **Holding B:** for libraries that touch auth, crypto, or serialization, prefer a
  well-maintained third-party package over an in-house version — the security surface
  dominates.

Facing *"should we pull in a small JWT-signing library?"*, Holding A seems to say
reimplement — it's small. But the decider **distinguishes** A: this code touches crypto, so
the condition that makes A apply (trivial, low-stakes) does not hold, and Holding B governs
instead. A is not overruled; the two rules coexist because their conditions partition the
space, and distinguishing is how an agent picks the right one.

## A worked example, end to end

The thesis is easiest to see run through a single decision.

1. **A decision is made and recorded.** A team chooses cursor-based pagination for a new
   `/events` endpoint that can return an unbounded collection. The record captures the
   context, the options weighed, and the choice.
2. **A holding is extracted, in the record.** Alongside the decision, the record carries the
   reusable rule: *"When an endpoint returns a collection that can grow unbounded, require
   cursor-based pagination from v1 — retrofitting it is a breaking change."* The decision is
   dated; the holding is evergreen.
3. **The holding is activated.** A link to it (or the rule itself) is placed in the
   repository's `AGENTS.md` so it is in front of coding and review agents by default, not
   conditional on a search succeeding. See [[holding-activation]].
4. **A later application just follows it — no new record.** Months later, an agent adds a
   `/orders` endpoint. The holding is already in front of it (step 3), the conditions match
   (unbounded collection), so it applies cursor pagination and cites the holding *in a code
   comment* (`// cursor pagination required by HOLDING-014`). Adding a conventional endpoint
   is below the [[decision-triage|recording threshold]] — minting a decision record for every
   routine application would just flood the precedent base. The citation lives in the code,
   where the next reader is.
5. **A departure is proposed, then ratified.** Another agent adds `/config/flags`, which
   returns a small, bounded set. The holding is retrieved but looks like it should be
   **distinguished** — the "can grow unbounded" condition fails — so the agent *proposes*
   offset pagination with the reason written up and routes it to a reviewer, who **ratifies**
   the carve-out ([[escalation-and-oversight]]). The holding is untouched. This is the
   asymmetry: a routine following needs only a code citation, but setting a holding aside is a
   change to the precedent base — it must be recorded and ratified so the next decider sees
   the carve-out. See [[following#citation-can-be-lighter-than-a-record|how heavy a following is]].
6. **If the rule expired, it would be overruled.** Were the platform to adopt a streaming
   protocol that makes cursors obsolete, the holding would be **overruled** and superseded —
   and, because activation put it in `AGENTS.md`, the change has a concrete surface to
   propagate from.

That is the whole loop: a decision yields a holding, the holding is activated, and later
decisions *follow*, *distinguish*, or *overrule* it — each leaving a cited trail, whether in
a new record or just a code comment.

## How agents apply it

Under stare decisis, an agent **retrieves and applies before it reasons from scratch**. The
full policy is the [[agent-reasoning-loop|agent reasoning loop]]:

1. Parse the current context.
2. Retrieve relevant decision records — from the store, or, for the highest-value holdings,
   preloaded into `AGENTS.md` so they are in context by default.
3. Extract their holdings.
4. Evaluate each holding's [[context-matching|applicability conditions]].
5. Apply matching holdings — [[following]] them, and recording the citation.
6. When none applies — or one must be set aside or overruled — **propose it for human
   ratification** rather than minting it autonomously; the agent, a human, or both may draft
   it, but reviewers confer its authority. See [[escalation-and-oversight]].

Holdings are not the *only* thing in that context. Most organizations already codify a body of
standing rules — security policies, engineering standards, platform conventions — and put them
in front of agents through `AGENTS.md` and similar always-loaded instructions. Stare decisis
adds a **precedent layer beside that codified layer; it does not replace it.** An agent reasons
over both: it applies the standing policies and standards it is given *and* the [[holding|holdings]]
it retrieves. The two are complementary — codified rules state what is *required*, while
decision records carry the accumulated judgment those rules leave unwritten: the *why* behind a
class of choices. See [[holding-activation]] and [[policy-vs-directive]].

Making the holding **explicit** is what unlocks this, and three benefits follow directly:

- **It anchors agent reasoning in validated patterns.** Instead of reasoning from a blank
  page — where fluency can outrun correctness — the agent starts from a rule the
  organization already vetted, and any departure is explicit and reviewable.
- **It lets review agents extend judgment to new questions.** A holding is a *principle*,
  not just a record of one outcome. A reviewing agent can take the rule and test it against
  a situation no one has decided yet, rather than re-litigating from zero. The same holdings
  loaded for authoring become acceptance criteria for review — enforcement, not just
  documentation. See [[validating-holdings-with-agents]].
- **It gives review agents a compliance check.** A reviewer can verify the coding agent
  actually applied stare decisis: that an applicable holding was followed and cited, or that
  a departure was [[distinguishing|distinguished]] for a stated reason rather than ignored.
  It is also the moment to catch the inverse — a choice that *should* have minted a new
  record but went undocumented — so the precedent base stays honest as the code grows.

## What it buys, and what it doesn't

The honest case is narrower than "agents now reason like courts," and the limits are part of
the thesis.

**What it buys.** Consistency across sessions and repos, because the same context resolves
the same way. Less repeated reasoning, because settled questions stay settled. Fewer
arbitrary or hallucinated choices, because judgment is anchored to precedent. And a
*transparent, inspectable reasoning path* — which matters because the frontier weakness in
LLM reasoning is not answers but **auditability**: capability on expert reasoning benchmarks
is climbing fast, yet models still reach conclusions through opaque or invalid argument
paths. A holding applied under stare decisis supplies the audit trail that raw capability has
not. See [[reasoning-quality-trend]].

**What it doesn't.** Three limits are real and named elsewhere in the wiki:

- **Consistency is bounded by coverage.** Stare decisis only governs where a holding exists.
  An organization records a fraction of what it decides, so the precedent space is sparse and
  the agent silently free-reasons in the gaps — and a *missed* holding fails invisibly, where
  a *distinguished* one is reviewable. Building consistency therefore means recording more
  decisions, in tension with the discipline of recording only what's worth it. See
  [[precedent-coverage]] and [[decision-triage]].
- **Authority comes from ratification, not authorship.** A record is *drafted* — by a human,
  an agent, or the two together — but it becomes the team's decision only when the right
  reviewers **ratify** it; the drafter never holds the authority, the approval does. So a
  rule's weight tracks *who ratified it*, not who wrote it — an architecture board's ruling
  binds harder than one two teammates waved through ([[binding-vs-persuasive-precedent]]). The
  honest limit is narrower than "no process": reviewers are colleagues rather than neutral
  parties and there is no appellate check, so a ratified holding is only ever as strong as the
  review standing behind it.
- **Application is still a reasoning act.** Deciding *"does this holding apply here?"* is
  itself a judgment the same fallible model makes. Holdings *reduce* the failure mode; they
  do not eliminate it. Whether a holdings-anchored agent measurably out-reasons the same
  model working free-form is, honestly, still untested.

These are not footnotes to route around — they are the open edges the rest of the wiki works
on. See [[open-questions]].

## Where to go next

- **The argument in full** → [[holding|Holding]] · [[stare-decisis|Stare decisis]] · [[precedent|Precedent]] · [[decision-record|Decision record]]
- **How an agent uses it** → [[agent-reasoning-loop|The agent reasoning loop]] · [[holding-activation|Holding activation]]
- **What a holding looks like as data** → [[holding-schema|Holding schema]]
- **Where the limits are** → [[precedent-coverage|Precedent coverage]] · [[reasoning-quality-trend|The reasoning-quality trend]] · [[open-questions|Open questions]]
- **Where the ideas come from** → [[karpathy-llm-wiki|Karpathy: LLM Wiki]] · [[nygard-adr-2011|Nygard: Documenting Architecture Decisions]]
- **Everything in the wiki** → [[catalog|Catalog]]

---

This wiki is assembled and maintained by an LLM from curated research, following the
[LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern.
See [[catalog|the catalog]] for all pages and `AGENTS.md` for how it is maintained.
