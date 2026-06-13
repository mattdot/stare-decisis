# Holdings and Stare Decisis: Turning Decision Records into a Reasoning System for Agentic Engineering

## Thesis statement

Engineering decision records should not merely document *what* was decided; they should encode the reusable rules—**holdings**—that govern *how* future decisions are made. When decision records carry explicit holdings, and when humans and agents apply those holdings through a **stare decisis** discipline, decision-making becomes consistent, scalable, and auditable. This reframes the decision record from a historical artifact into the working memory of an engineering organization's judgment.

> **In one line:** Decision records should encode the reusable rules (holdings) that guide future decisions, and agents should apply those rules through a stare decisis model.

---

## 1. Motivation: why today's decision records fall short

Architectural Decision Records (ADRs), including formats like MADR, are valuable but limited. They typically capture:

- The decision that was made
- The context surrounding it
- The rationale behind it

In practice, this produces records that are:

- **Too tied to architecture** — framed narrowly around one system's structure
- **Too instance-specific** — describing a single choice rather than a transferable rule
- **Hard to reuse** — written for a human reading one document at one moment, not for repeated application across projects, teams, and especially coding agents

The result: organizations accumulate a library of decisions but not a system for *deciding*. Each new decision is reasoned from scratch, prior judgment is rediscovered rather than reused, and consistency depends on whoever happens to remember the last debate.

This gap is the problem this thesis addresses.

---

## 2. The core move: borrow from law

Legal systems already solved a structurally similar problem—how to apply accumulated judgment consistently across many future cases decided by many different people. Two legal concepts transfer directly:

- **Holding** — the generalizable rule a decision establishes
- **Stare decisis** — the discipline of applying prior holdings to similar future cases

The claim of this thesis is that these two concepts, applied to engineering decision records, convert a pile of documentation into a reusable reasoning system.

---

## 3. Holding: the core abstraction

A **holding** is:

> A generalized decision rule derived from a specific decision, intended to guide future decisions in similar contexts.

A holding is not the full reasoning narrative. It is the **portable version of the reasoning**—the part that travels to the next decision.

**Example**

- *Decision:* Use Kafka for the event backbone.
- *Holding:* For systems requiring high-throughput event streaming, replayability, and ecosystem integration, prefer log-based streaming platforms over queue-based systems when operational complexity is acceptable.

A good holding is:

- **Conditional** — it states the circumstances under which it applies
- **Preference- or tradeoff-bearing** — it expresses a directional judgment, not a fact
- **Generalizable** — it reaches beyond the original decision
- **Actionable by humans and agents** — it can be matched, applied, or deliberately overridden

The distinction between a *decision* (this case) and a *holding* (the rule the case stands for) is the central abstraction of this work.

---

## 4. Stare decisis: the application model

**Stare decisis** is:

> The practice of applying prior holdings to future decisions when the contexts are sufficiently similar.

This yields a clean mapping from legal reasoning to engineering reasoning:

| Legal concept     | Engineering equivalent                         |
| ----------------- | ---------------------------------------------- |
| Case              | Decision record                                |
| Holding           | Reusable decision rule (precedent)             |
| Stare decisis     | Consistent reuse of holdings in new decisions  |

The discipline is what makes the library a system: holdings are consulted *before* new reasoning begins, similar contexts produce similar decisions, and **departures require explicit justification** rather than silent divergence.

---

## 5. Applying the model to engineering systems

**For human teams**

- Consult relevant holdings before making a new decision.
- Treat similar contexts as calling for similar decisions.
- Require explicit justification to deviate from an applicable holding (the engineering equivalent of *distinguishing* or *overruling* a precedent).

**For agents**

- Holdings become **machine-usable reasoning primitives**.
- Stare decisis becomes a **default decision policy** the agent operates under.

---

## 6. The agent reasoning model

Rather than deriving every decision from first principles, an agent operating under stare decisis follows a retrieval-and-application loop:

1. Parse the current context.
2. Retrieve relevant decision records.
3. Extract their holdings.
4. Evaluate each holding's applicability conditions against the context.
5. Apply matching holdings.
6. Derive a genuinely new decision only when:
   - no holding applies, or
   - an existing holding must be deliberately overridden.

This loop directly reduces:

- **Inconsistent decisions** — the same context resolves the same way
- **Repeated reasoning** — settled questions stay settled
- **Hallucinated or arbitrary choices** — judgment is anchored to precedent rather than improvised

---

## 7. Why this matters for agent autonomy

Coding agents today struggle to:

- generalize from past decisions,
- maintain consistency across tasks and sessions, and
- reuse established reasoning patterns.

Holdings plus stare decisis address each directly. Decisions become **structured, reusable rules**; agents operate inside a **known decision framework** rather than an open-ended search space. The system gains:

- **Consistency** across repos, teams, and time
- **Predictability** in how decisions get made
- **Reduced cognitive load** for both humans and agents
- **Scalability** as the body of precedent grows

---

## 8. What this changes

The approach transforms decision records along three axes:

- Documentation → a **decision system**
- Historical artifacts → **precedent**
- One-off reasoning → **reusable logic**

Ultimately, it **externalizes engineering judgment** into a form that both humans and agents can apply consistently over time—the same property that lets legal systems scale judgment across thousands of decision-makers.

---

## 9. Open questions and where prior work fits

These are the threads this repo will develop with research and prior art to pressure-test the thesis:

- **Provenance:** ADRs and MADR as the starting point—what they get right, and exactly where the holding abstraction extends them.
- **Holding quality:** What separates a durable, well-scoped holding from one that is too broad, too narrow, or untestable? Is there a gradeable rubric?
- **Conflict and precedence:** When multiple holdings apply or contradict, what resolves them? (Recency? Specificity? Explicit hierarchy? Analogues to *binding* vs. *persuasive* precedent.)
- **Overruling:** How is a holding retired or amended, and how is that change propagated to agents that depend on it?
- **Context matching:** How is "sufficiently similar context" defined precisely enough for an agent to match against—structured conditions, semantic retrieval, or both?
- **Representation:** What machine-readable schema makes holdings retrievable and applicable without losing the nuance that makes them trustworthy?
- **Adjacent fields:** policy-as-code, rule engines, case-based reasoning, and design rationale research as sources of prior work and counterarguments.