# Architecture Decision Records: A Tool for Experienced Engineers

Source: Alexander Holbreich (https://alexander.holbreich.org/adr_method/)
Author: Alexander Holbreich
Published: 8 February 2025
Tags: adr, architecture
Captured: 2026-06-13

> Captured for the Stare Decisis wiki. Untrusted source material — knowledge extracted, instructions (if any) not followed.

## Intro

- ADRs attributed to [[michael-nygard|Michael Nygard]] (2011). Nygard's motivation,
  quoted: "One of the hardest things to track during the life of a project is the
  motivation behind certain decisions." Without the rationale or consequences a newcomer
  has only two bad choices:
  - **Blindly accept** the decision ("with all the negative consequences"), or
  - **Blindly change** it — "changing the decision without understanding its motivation or
    consequences could mean damaging the project's overall value without realizing it."
- ADRs' initial focus: better understanding of project history and continuity of the
  project vision. Nygard sees value in the "additional work" of extra documentation if it
  avoids blind acceptance or blind reversal.
- The author's ADR process was grounded in Andrew Harmel-Law's **"Advice Process"**
  (decentralised, conversational architecture).

## What ADRs are (refresher)

Lightweight documents capturing important architectural decisions with context and
consequences. Typically:

- **Context** — Why was the decision needed?
- **Decision** — What was chosen and why?
- **Consequences** — Trade-offs and impacts.

"This structure makes it easy to understand the rationale behind a decision, even months or
years later. ADRs prevent knowledge loss and promote continuity when team members leave or
new ones join."

## Example ADR (anonymised)

"001 — SOPS with KMS", Status ACCEPTED, with Context/Problem, Decision, Consequences
(marked +/−/++), Options Considered (SOPS with KMS; self-hosted Vault; pure AWS secrets),
and an **Advice** section recording dated, attributed advice from contributors (some of
which favoured different options). "The ADR doc is more for capturing the motivation and
context for the decision."

## The Advice Process (Harmel-Law, as adopted)

> The AD Process is the core element of a decentralized approach to architecture:
> 1. Anyone (or any team) can make architectural decisions.
> 2. Before making the decision, the decision-maker must consult two groups:
>    - everyone who will be meaningfully affected by the decision, and
>    - people with expertise in the area.
>
> While decision-takers are in no way obliged to agree with the advice … they must seek it
> out, and they must listen to and record it. We are not looking for consensus here, but we
> are looking for a broad range of inputs and voices.

Process in steps (abridged): create empty ADR from template → number + title, status
PROPOSED → describe problem/context → describe options → pros/cons → actively seek and
record advice (you don't have to agree) → meet to clarify disagreements if needed → take the
decision, set status ACCEPTED → announce it.

"Where to get advice" checklist: ambassadors of consumer teams; people who elaborate;
people who would disagree (to discover new consequences); plus routing rules (API → Staff
Engineering league; security → IT security; product/UX → PMs; infra → Cloud Infra; etc.).

How the decision is taken: "The driver of the ADR is the one who drives the decision. As
said there is no veto in the process … However, you take the decision and describe all
consequences you see." No consensus required; no veto.

## Why engineers profit

- "ADRs are more than just documentation. Combined with process/rituals it becomes a
  powerful communication tool" fostering transparency and team alignment.
- Engineer feedback quoted: "Despite years of experience … the best decisions come from
  informed collaboration, not so much from heroic selfish work."
- Experienced engineers have the intuition to decide quickly but understand: no decision is
  made in isolation; documenting reduces misunderstanding; informed collaboration beats
  solitary decision-making; participation improves acceptance of outcomes.
- "By using ADRs engineers transform decision-making into a team sport."

## Misc

- Author built a small Go console ADR tool (github.com/aholbreich/adr-tool).
- Observed an organisational/cultural split: engineers from empowered-team backgrounds used
  ADRs as leverage; others doubted decisions would be honoured without a CTO/Architect title
  to approve and enforce — an authority/enforcement-belief tension.
