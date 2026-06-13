---
description: "Health-check the LLM wiki for contradictions, stale claims, orphan pages, missing concepts, and broken cross-references"
argument-hint: "[scope=...] [fix={true|false}]"
---

# Lint the wiki

Run a health check over the wiki and report findings. Follow the lint operation in
[AGENTS.md](../../AGENTS.md).

## Inputs

- ${input:scope}: (Optional) Limit the check to a folder or topic (for example
  `concepts/`). Defaults to the whole `content/` tree.
- ${input:fix:false}: (Optional, defaults to false) Apply low-risk fixes automatically.
  Judgment calls are always queued for the user regardless of this setting.

## Required Steps

### Step 1: Survey the wiki

1. Read `content/catalog.md` and the pages in scope.
2. Build the set of pages, their tags, and their inbound/outbound wikilinks.

### Step 2: Detect issues

Check for each of the following and collect findings with file links:

1. **Contradictions** — pages that make conflicting claims. Flag; never silently
   reconcile.
2. **Stale claims** — assertions a newer source has superseded.
3. **Orphan pages** — pages with no inbound wikilinks.
4. **Missing concepts** — ideas referenced but lacking their own page.
5. **Broken or missing cross-references** — wikilinks that resolve nowhere, or expected
   links that are absent.
6. **Gaps** — places a targeted source or web search would strengthen the wiki.

### Step 3: Report and remediate

1. Present findings grouped by category, each with a file link and a suggested action.
2. If `${input:fix}` is true, apply only low-risk fixes (adding a missing back-link,
   fixing a typo in a wikilink target, adding a catalog entry). Leave contradictions,
   overrides, and content rewrites for the user to decide.
3. Suggest next sources to `/ingest` or questions to `/query`.
4. Append a `## [YYYY-MM-DD] lint | <summary counts>` line to `content/log.md`.

## Required Protocol

1. Read before judging; base findings on actual page contents and link structure.
2. Flag contradictions and stale claims — do not auto-resolve them.
3. Apply automatic edits only when `${input:fix}` is true and the change is low-risk.

---

Begin by reading `content/catalog.md` and the pages within `${input:scope}`.
