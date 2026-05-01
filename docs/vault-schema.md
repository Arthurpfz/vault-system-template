# Vault schema

The vault is plain markdown on disk. No database, no proprietary format. Obsidian opens it directly, and so does any text tool.

## Folder layout

```
vault/
├── wiki/
│   ├── index.md          ← topic-led entry point (browse here first)
│   ├── log.md            ← every wiki op, dated
│   ├── decisions.md      ← architectural / project decisions
│   ├── roadmap.md        ← open work
│   ├── sources/
│   │   ├── bookmarks/    ← URL bot writes here
│   │   └── voice-notes/  ← voice bot writes here
│   ├── entities/         ← people, companies, products
│   ├── concepts/         ← ideas, frameworks, methodologies
│   ├── learnings/        ← takeaways aggregated by topic
│   └── lists/            ← /todos, /projects, /other master lists
└── raw/                  ← immutable source dumps (never modify)
```

## Frontmatter

Every file has YAML frontmatter at the top:

```yaml
---
title: Title in plain text
type: source | entity | concept | learning | project | comparison | output | topic
created: 2026-04-27
updated: 2026-04-27
tags: [bookmark, ai]
url: https://...               # for sources only
author: ...                    # for sources only
---
```

The `type:` field is canonical. Any future "flat vault" refactor uses `type:` as the type carrier instead of folder location, so wikilinks survive a reorganisation.

## Wikilink relationships

Any frontmatter field whose values are `[[wikilinks]]` is treated as a relationship. The field name itself doesn't matter — `Topics:`, `Mentioned:`, `Used By:`, `Related:` all work. This lets the writer (LLM or human) invent appropriate relationship names without a fixed taxonomy.

```yaml
---
title: Karpathy's LLM Wiki
type: concept
Topics: [[ai-agents]] [[knowledge-management]]
Mentioned: [[andrej-karpathy]]
---
```

In Obsidian's graph view, every `[[wikilink]]` becomes an edge regardless of which field carries it.

## Source files (the inbox)

Bookmarks and voice notes land in `wiki/sources/<type>/`. Their format is consistent:

```markdown
---
title: ...
type: source
url: https://...
created: 2026-04-27
tags: [bookmark, youtube]
---

# Title

**URL** · **Saved** · **Author**

## Summary

A few paragraphs of LLM-generated summary.

## Raw Content

<details>
<summary>Click to expand transcript / article body</summary>

(truncated to ~5000 chars)

</details>
```

Source files are write-once. They're the historical record of what was captured. Don't edit them after creation — the weekly promote depends on them being immutable input.

## Promoted pages (the wiki proper)

`wiki/entities/`, `wiki/concepts/`, `wiki/learnings/` are written by the weekly promote job (and occasionally hand-edited). Their format is open — there's no rigid template — but they should:

- Cite their sources via `[[wikilinks]]` to `sources/...` files
- Use confidence tagging if generated: `extracted` | `inferred` | `ambiguous`
- Stay short and aggressively link rather than restate

## File naming

Filenames are slugs: lowercase, `[a-z0-9-]` only, dashes for word boundaries.

- Bookmark from a tweet: `x-{author-handle}-{tweet-id}.md`
- Bookmark from YouTube: `yt-{video-id}.md`
- Bookmark from an article: `article-{hostname}-{path-slug}.md`
- Voice note: `voice-{date}-{slug}.md`
- Entity: `andrej-karpathy.md`
- Concept: `llm-wiki-pattern.md`
- Learning aggregator: `triathlon (learnings).md`

The `.md` extension is required everywhere; tooling assumes it.

## Allowed write paths

If the writer is an n8n Vault Writer webhook (recommended), it should validate every write against an allow-list regex. A reasonable starting set:

```
wiki/sources/bookmarks/[a-z0-9-]+\.md
wiki/sources/voice-notes/[a-z0-9-]+\.md
wiki/entities/[a-z0-9-]+\.md
wiki/concepts/[a-z0-9-]+\.md
wiki/learnings/[^/]+\.md
wiki/lists/(todo|project-ideas|other)\.md
```

Deny everything else by default. This blocks path traversal and stops the agent from accidentally writing into `raw/` or the wiki root.

## Index and log

- **`wiki/index.md`** is topic-led. The "By Topic" section comes first (e.g. AI, finance, learning, triathlon), with inline links into entities/concepts. The flat type-grouped catalog comes after.
- **`wiki/log.md`** records every wiki operation: ingestion runs, promotes, lints. Most-recent first. Useful for "what did I ingest last Friday?" queries.
- **`wiki/decisions.md`** logs architectural decisions across the system. Not just for the vault — for everything in the broader infra. Most-recent first.
- **`wiki/roadmap.md`** lists open work. When something gets done, it moves to `decisions.md` with a dated entry.
