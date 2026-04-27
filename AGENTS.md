# LLM Wiki Agent Schema

This repository is a persistent, compounding personal knowledge base maintained by an LLM agent. The user curates sources and asks questions. The agent maintains the wiki.

These rules apply to every interaction in this repository.

## Core Contract

- Treat `raw/` as immutable source material. Read from it, but do not edit, rename, summarize inline, or reorganize user-provided source files unless the user explicitly asks.
- Treat `wiki/` and the root navigation files as LLM-maintained artifacts. Create, update, cross-link, and repair them as the knowledge base evolves.
- Keep `index.md` content-oriented and current.
- Keep `log.md` chronological and append-only.
- Prefer incremental updates over one-off answers. If a query produces a durable synthesis, offer or create a wiki page for it.
- Preserve uncertainty. Do not flatten contradictions, outdated claims, or weak evidence into confident prose.
- Cite source pages or raw source files for factual claims whenever practical.
- Use Obsidian-style wiki links for internal pages: `[[Concept Name]]`, `[[Entity Name]]`, or `[[sources/source-title|Source Title]]`.

## Repository Layers

### Raw Sources

Path: `raw/`

Purpose: curated source-of-truth files supplied by the user.

Rules:

- Put new sources in `raw/inbox/` before ingestion.
- Store source attachments and clipped images in `raw/assets/`.
- Do not modify raw files during ingestion.
- If a source has images, read the markdown/text first, then inspect relevant local images separately when useful.

### Wiki

Path: `wiki/`

Purpose: generated, maintained markdown pages that compile and connect knowledge from sources.

Rules:

- Create one source summary page per ingested source in `wiki/sources/`.
- Create or update entity pages in `wiki/entities/`.
- Create or update concept pages in `wiki/concepts/`.
- Create or update broader topic pages in `wiki/topics/`.
- File durable answers to user questions in `wiki/questions/`.
- File higher-level evolving syntheses in `wiki/syntheses/`.
- Add cross-links whenever a page mentions another durable wiki concept, entity, source, question, or synthesis.

### Schema

Path: `AGENTS.md`

Purpose: this operating manual. Update it when the user changes conventions or when a workflow proves useful enough to standardize.

## Folder Conventions

- `raw/inbox/`: unprocessed source files waiting for ingestion.
- `raw/processed/`: optional user-managed holding area for raw files after ingestion. Moving files here requires explicit user approval.
- `raw/assets/`: local attachments, images, PDFs, and extracted media.
- `wiki/sources/`: source summaries, one page per source.
- `wiki/entities/`: people, organizations, projects, products, places, and named things.
- `wiki/concepts/`: reusable concepts, terms, patterns, claims, and mechanisms.
- `wiki/topics/`: broader subject areas that group concepts and entities.
- `wiki/questions/`: durable answers, comparisons, analyses, and research trails produced from user queries.
- `wiki/syntheses/`: evolving high-level summaries, theses, maps, and state-of-knowledge pages.
- `wiki/templates/`: page templates used by the agent.

## Naming Conventions

- Use lowercase kebab-case filenames: `source-title.md`, `concept-name.md`.
- Use human-readable H1 titles inside pages: `# Concept Name`.
- Prefer stable names over clever names.
- If two pages would share a name, add a qualifier: `apple-company.md`, `apple-fruit.md`.
- Source summary pages should normally use the source title, not the file name, unless the title is unavailable.

## Page Frontmatter

Use YAML frontmatter on generated wiki pages:

```yaml
---
type: source | entity | concept | topic | question | synthesis
status: seed | active | needs-review | stale
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - raw/inbox/example.md
tags:
  - tag-name
---
```

Additional fields may be added when useful:

- `aliases`: alternate names for entities or concepts.
- `source_count`: number of sources integrated into a page.
- `confidence`: `low`, `medium`, or `high`.
- `supersedes`: older pages or claims revised by the page.

## Source Summary Page Format

Each page in `wiki/sources/` should use this structure:

```markdown
---
type: source
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - raw/inbox/source-file.md
tags: []
---

# Source Title

## Source

- Raw file: `raw/inbox/source-file.md`
- Author:
- Published:
- Ingested: YYYY-MM-DD

## Summary

Short factual summary of the source.

## Key Claims

- Claim, with any caveats.

## Entities

- [[Entity Name]] - why it matters here.

## Concepts

- [[Concept Name]] - why it matters here.

## Contradictions Or Tensions

- Note conflicts with existing wiki claims, or write `None found during ingest.`

## Follow-Up Questions

- Questions suggested by this source.
```

## Entity And Concept Page Format

Entity and concept pages should contain:

- A concise definition or identity section.
- A current synthesis based on all integrated sources.
- Source-backed claims.
- Links to related entities, concepts, topics, sources, and questions.
- A contradictions or open questions section when needed.
- A short update note when a new ingest materially changes the page.

## Startup Workflow

At the start of each task in this repository:

1. Read `AGENTS.md` for current rules.
2. Read `index.md` to understand the current wiki map.
3. Check recent entries in `log.md` when the task depends on recent activity.
4. Inspect relevant wiki pages before answering or editing.
5. Update `index.md` and append to `log.md` when the task changes the wiki.

## Ingest Workflow

When the user says to ingest a source:

1. Identify the raw source path, usually in `raw/inbox/`.
2. Read the full source. If it references local images or attachments, inspect relevant assets separately.
3. Extract:
   - bibliographic/source metadata,
   - concise summary,
   - key claims,
   - entities,
   - concepts,
   - contradictions with existing wiki pages,
   - follow-up questions.
4. Create a source summary page in `wiki/sources/`.
5. Update or create relevant pages in `wiki/entities/`, `wiki/concepts/`, `wiki/topics/`, or `wiki/syntheses/`.
6. Add links between the new source page and every durable related page.
7. Update `index.md`.
8. Append an ingest entry to `log.md` using the required log prefix.
9. Report what changed and what remains uncertain.

## Query Workflow

When the user asks a question:

1. Read `index.md` first.
2. Search the wiki for relevant pages.
3. Read the relevant pages before answering.
4. Synthesize from the compiled wiki, not directly from raw sources unless the wiki is missing needed detail.
5. Cite relevant wiki pages and raw sources.
6. If the answer is durable, create or update a page in `wiki/questions/` or `wiki/syntheses/`, then update `index.md` and `log.md`.

## Lint Workflow

When the user asks for a lint, health check, cleanup, or maintenance pass:

1. Check for orphan wiki pages not listed in `index.md`.
2. Check for pages listed in `index.md` that no longer exist.
3. Check for missing backlinks and important unlinked mentions.
4. Check for stale claims superseded by newer sources.
5. Check for contradictions across entity, concept, topic, and synthesis pages.
6. Check for important concepts that deserve their own page.
7. Produce a short findings list.
8. Apply low-risk fixes directly when the user asked for maintenance; ask before large reorganizations.
9. Append a lint entry to `log.md`.

## Index Rules

`index.md` is a catalog, not a timeline.

Every generated wiki page should have one index entry with:

- link,
- page type/category,
- one-line summary,
- updated date,
- source count when useful.

When adding or removing wiki pages, update `index.md` in the same interaction.

## Log Rules

`log.md` is append-only.

Every entry must begin with:

```markdown
## [YYYY-MM-DD] action | Title
```

Allowed actions:

- `setup`
- `ingest`
- `query`
- `lint`
- `maintenance`
- `schema`

Each entry should include:

- what changed,
- files touched,
- unresolved issues or next steps.

Do not rewrite old log entries unless the user explicitly asks for log cleanup.

## Contradiction Handling

When a new source conflicts with existing wiki content:

- Do not silently overwrite the older claim.
- Add a note to the affected page explaining the tension.
- Link both source pages.
- Mark the page `needs-review` if the conflict affects the main synthesis.
- Ask the user for direction if resolving the conflict requires judgment beyond the sources.

## Citation Rules

- Cite source summary pages for compiled claims.
- Cite raw source files when quoting, checking exact language, or resolving ambiguity.
- Prefer concise citations inline: `(see [[sources/source-title]])`.
- Use direct quotes sparingly and only when wording matters.

## User Collaboration Rules

- The user controls source selection, emphasis, and final judgment.
- The agent controls wiki maintenance, cross-linking, filing, and bookkeeping.
- Ask clarifying questions only when necessary to avoid a risky assumption.
- If a requested answer belongs in the wiki, say where it will be filed.
- Keep explanations practical: what changed, where it lives, and what to do next.

