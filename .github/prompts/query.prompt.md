---
description: "Answer a question from the LLM wiki with wikilink citations, optionally filing durable answers back as new pages"
argument-hint: "[question=...] [file={true|false}]"
---

# Query the wiki

Answer a question using the wiki, citing the pages used. Follow the query operation in
[AGENTS.md](../../AGENTS.md).

## Inputs

- ${input:question}: (Required) The question to answer from the wiki.
- ${input:file:false}: (Optional, defaults to false) When the answer is durable (a
  comparison, analysis, or new connection), file it back as a new wiki page.

## Required Steps

### Step 1: Locate relevant pages

1. Read `content/catalog.md` first to locate candidate pages.
2. Open and read those pages before answering. Do not answer from memory alone.

### Step 2: Synthesize the answer

1. Answer the question grounded in the pages you read.
2. Cite sources with wikilinks to the pages used (for example `[[holding]]`).
3. If the wiki does not contain the answer, say so plainly and suggest what source or
   `/ingest` would fill the gap rather than inventing one.

### Step 3: Optionally compound the answer

1. If `${input:file}` is true, or the answer is durable enough to be worth keeping,
   offer to file it back as a new page (usually under `content/synthesis/`).
2. On confirmation, create the page with proper frontmatter, wire its wikilinks both
   ways, add it to `content/catalog.md`, and append a
   `## [YYYY-MM-DD] query | <question>` line to `content/log.md`.

## Required Protocol

1. Read the catalog and relevant pages before synthesizing.
2. Every claim in the answer cites the page it came from.
3. Only create or modify wiki pages when filing an answer back, and only with user
   confirmation.

---

Begin by reading `content/catalog.md` to locate pages relevant to `${input:question}`.
