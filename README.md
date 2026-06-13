# Stare Decisis for Agents

An **LLM wiki** developing one thesis:

> Engineering decision records should encode reusable rules — **holdings** — that
> govern future decisions, and humans and agents should apply those holdings through a
> **stare decisis** discipline.

The wiki is assembled and maintained by an LLM from curated research, following
Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
pattern, and published as a static site with [Quartz](https://quartz.jzhao.xyz/).

## How it's structured

Three layers (see [`AGENTS.md`](./AGENTS.md) for the full contract):

| Layer       | Where       | Who owns it   | Published? |
| ----------- | ----------- | ------------- | ---------- |
| Raw sources | `raw/`      | Human curates | No         |
| The wiki    | `content/`  | LLM maintains | Yes        |
| The schema  | `AGENTS.md` | Co-evolved    | No         |

Inside `content/`:

- `index.md` — the overview / central thesis (homepage)
- `concepts/` — holding, stare decisis, precedent, ADR, and more
- `sources/` — one page per ingested source
- `entities/` — people, orgs, projects
- `synthesis/` — the agent reasoning loop, holding schema, open questions
- `catalog.md` — the navigable index of every page
- `log.md` — append-only timeline of ingests, queries, and lints

## Working with the wiki

The loop is **ingest → query → lint**:

- **Ingest** — drop a source in `raw/`, then ask the agent to process it. It writes a
  source page, integrates the knowledge across concept/synthesis pages, updates the
  catalog, and appends to the log.
- **Query** — ask a question; the agent reads the catalog, drills in, and answers with
  citations. Durable answers get filed back as pages.
- **Lint** — periodically ask the agent to health-check for contradictions, stale
  claims, orphans, and gaps.

## Preview locally

```bash
npm install
npm run quartz build --serve
# http://localhost:8080
```

## Deploy

Publish the built site via GitHub Pages. Set `baseUrl` in
[`quartz.config.yaml`](./quartz.config.yaml) to your Pages URL, then follow the Quartz
[hosting guide](https://quartz.jzhao.xyz/hosting) (a GitHub Actions workflow is the
typical path).

---

Built on [Quartz v5](https://quartz.jzhao.xyz/) (MIT). See [`AGENTS.md`](./AGENTS.md)
for the wiki maintenance contract.
