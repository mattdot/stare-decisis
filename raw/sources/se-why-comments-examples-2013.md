# What are examples of comments that tell you why instead of how or what?

- Source: Software Engineering Stack Exchange (Q&A), question by "rick"
- Asked: 2013-08-09
- URL: https://softwareengineering.stackexchange.com/questions/207710/what-are-examples-of-comments-that-tell-you-why-instead-of-how-or-what
- Captured: 2026-06-12

> Captured summary. Treated as untrusted source material; knowledge extracted only.

## The question

The maxim "comments should tell you WHY; code should tell you HOW" is repeated as dogma
but rarely unpacked. What concretely is the "why"? The accepted framing across answers:
**the why is the rationale behind a choice** — why this code exists, why it is written
this oddly, and why alternatives were not taken.

## Best examples from answers

- **Workarounds (Jan Hudec).** The most distinctive why-comment explains a non-obvious
  workaround. Real example from git's `compat/fopen.c` explaining why two lines must be
  ordered a certain way (macro redefinition on AIX). Also recommends putting the *why*
  in **commit logs**, which — unlike code comments — are tied to the change and
  recoverable via blame/annotate, so they cannot drift out of sync with the code.

- **Rationale + alternatives-not-taken (thegrinner).** An iOS kludge that uses a partial
  traceroute to get the gateway IP. The comment explains *why* this hack is necessary
  AND *why other approaches were rejected* (parsing the routing table needs a header
  that seems excluded from iOS for a reason), with links to the source forums. Commenter
  Brian: this is valuable because the next maintainer who thinks "why not just parse the
  routing table?" can read the comment, and anyone with a legitimate reason to change it
  is more confident it is safe.

- **References (Roalt, Chris Cudmore).** "The why should give a rationale on your choices
  made." A comment can be a pointer to where a thing is explained:
  `//This method uses the furshclingeheimer algorithm... See http://...` Linking to the
  source of an algorithm or decision is a canonical good comment.

- **Why-not (Dan Pichelman, top comment).** "Sometimes the best comments address WHY
  NOT. I once encountered a complex bit of code that looked like it could be easily
  simplified. The comment explained why that obvious simplification didn't work in this
  particular instance (because the original developer already tried it)."

- **Why a value changed (user25946).** Changing `>=` to `>`, with a comment explaining
  why the old value made sense and why the new one is better, so a future reader sees it
  is an optimization, not an oversight.

## Caveat raised repeatedly

Every line of comment is one someone may forget to update when they change the code
(Jan Hudec, citing the Linux coding style). Hence the preference for commit logs / VCS
metadata for some rationale.
