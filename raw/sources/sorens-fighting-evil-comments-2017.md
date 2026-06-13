# Fighting Evil in Your Code: Comments on Comments

- Author: Michael Sorens (Redgate, Simple Talk)
- Published: 2017-06-28
- URL: https://www.red-gate.com/simple-talk/opinion/opinion-pieces/fighting-evil-code-comments-comments/
- Captured: 2026-06-12

> Captured summary. Treated as untrusted source material; knowledge extracted only.

## Core claim

It is meaningless to ask whether comments are good or bad without context. Sorens offers
a taxonomy of nine comment categories, each rated by how "evil" it tends to be. The
verdict that matters for this wiki: **comments explaining rationale (the "why") are 0%
evil** — often critical — while comments explaining *how/what* are ~95–100% evil
(refactor the code instead).

## The 9 categories (with evil rating)

| Category | Evil | Note |
| --- | --- | --- |
| Explaining complicated code ("what"/"how") | 95% | Refactor instead; clutters, drifts |
| Repeating the code in different words | 100% | Adds nothing; violates DRY |
| Markers (TODO/FIXME) | 25% | Useful for tracking unfinished work |
| **Explaining code rationale (the "why")** | **0%** | Shows intent; why choices/conventions were made |
| **Resource inclusion (references, provenance, links)** | **0%** | Points to source of an algorithm/decision |
| Witticisms | 75% | Cute, usually opaque later |
| API doc-comments | 25% | Good if meaningful, not signature-restating |
| Commented-out code | 100% | That is what source control is for |
| Syntax extension | 50% | Sometimes needed for compatibility |

## Key points for the thesis

- **Why AND why-not.** Quoting the discussion: "Great programmers tell you why a
  particular implementation was chosen [but] master programmers also tell you why other
  implementations were not chosen." Cites Atwood's Boyer-Moore example as illuminating
  both why and why-not.
- **References are first-class.** A comment giving a URL/name for where an algorithm or
  decision came from is explicitly 0% evil ("Resource inclusion"). "Adapted from
  http://..." is endorsed.
- **Search for "because."** To find the important why-comments in a codebase, grep for
  the word "because."
- **Comments have no safeguards.** "You cannot lint your comments. You cannot unit test
  your comments... there are no safeguards." So comments drift and can lie. Example of a
  comment that lied after a guard condition was deleted:

  ```csharp
  // Returns x + y or, if x or y is less than zero, throws an exception
  public int Add(int x, int y) { return x + y; }  // guard was removed; comment now lies
  ```

- Verdict on rationale comments: "Keep them. Nurture them. Shower them with kindness."
