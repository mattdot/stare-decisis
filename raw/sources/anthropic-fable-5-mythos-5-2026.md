---
source_url: https://www.anthropic.com/news/claude-fable-5-mythos-5
captured: 2026-06-12
publisher: Anthropic (announcement)
title: "Claude Fable 5 and Claude Mythos 5"
note: "Captured from the Anthropic announcement page. The headline benchmark comparison is published as an image and did not extract; numeric per-benchmark scores (including any legal score) are NOT available from this capture. Treat 'state-of-the-art' as the vendor's framing."
---

# Claude Fable 5 and Claude Mythos 5 — Anthropic announcement

> Captured copy for the wiki's `raw/` layer. Immutable. Original:
> <https://www.anthropic.com/news/claude-fable-5-mythos-5>. Published Jun 9, 2026.

## What they are

- **Mythos-class** = a tier of Claude models **above the Opus class** in capability. First
  was Claude Mythos Preview (April 2026, via Project Glasswing).
- **Fable 5** and **Mythos 5** are the **same underlying model**; they differ **only by
  safeguards**. Fable 5 = general use with safety classifiers (falls back to Opus 4.8 on
  cyber / bio-chem / distillation queries; triggers in <5% of sessions). Mythos 5 = cyber
  safeguards lifted, restricted to Glasswing partners + select biology researchers.
- Pricing: $10 / 1M input, $50 / 1M output tokens.

## Vendor capability claims (from the page)

- "State-of-the-art on nearly all tested benchmarks of AI capability." **The longer and
  more complex the task, the larger Fable 5's lead.**
- **Software engineering:** Stripe reported a codebase-wide migration on a 50M-line Ruby
  codebase done in a day (vs ~2 months by hand); highest on Cognition's FrontierCode eval.
- **Knowledge work / finance:** highest score on Hebbia's senior-level Finance Benchmark;
  first to break 90% on one partner's core analytics benchmark (a 10-pt jump over Opus).
- **Vision:** new SOTA; beat Pokémon FireRed with a vision-only harness.
- **Memory / long-context:** stays focused across millions of tokens; uses its own notes.
- **Mythos 5 science:** ~10x acceleration on aspects of drug design; first Claude to
  "consistently produce novel, compelling scientific hypotheses" (scientists preferred its
  molecular-biology hypotheses ~80% of the time vs Opus-class); novel genomics research.

## Legal-specific signal (qualitative only)

- One early-access partner (blind review): "our lawyers found its redlines matched or beat
  our current model every time." **No legal benchmark number is given on this page.**
- Reasoning described as "a clear step beyond Opus 4.8."

## Safety / governance notes

- New safety classifiers (cyber, bio/chem, distillation); external bug bounty found no
  universal jailbreaks in >1,000 hours (UK AISI made partial progress).
- 30-day data retention required for Mythos-class traffic (safety use only).
- **Top-of-page update (Jun 12, 2026):** "We are suspending access to Claude Fable 5 and
  Claude Mythos 5." A related post notes a **US government export-control directive to
  suspend all access** to both models.

## Note for this wiki

Fable/Mythos 5 are the current frontier reference point for the reasoning-quality thread.
But this page provides **no legal-reasoning benchmark score** for them — only a qualitative
blind-review redline claim. They do **not** appear on the [[scale-prbench-legal-2025|PRBench
Legal]] leaderboard captured separately. Any placement on the legal-reasoning trend must be
qualitative until a benchmarked legal score is available.
