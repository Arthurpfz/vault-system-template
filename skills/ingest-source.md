# Skill: Ingest source

> Process a fresh capture from `wiki/sources/` — sharpen the summary, add tags, link to existing entities.

## Trigger phrases

"ingest this bookmark" / "process this voice note" / "clean up this source"

## Inputs

- One file path inside `wiki/sources/bookmarks/` or `wiki/sources/voice-notes/`

## Process

1. **Read the source file** — frontmatter, summary, raw content
2. **Sharpen the summary** if needed:
   - Tighten to 2–4 short paragraphs
   - Remove filler ("the article discusses how...")
   - Keep specific numbers, names, claims
3. **Discovery pass** — extract 3–5 key concepts/entities. For each:
   - `grep -rli "<concept>" wiki/` to find existing pages
   - Note candidate wikilinks
4. **Add wikilinks** — inline-link aggressively in the summary body. If a concept already has a wiki page, link it. If it doesn't, do *not* create a stub — the weekly promote creates a page once a second source mentions it.
5. **Update frontmatter** — add `tags`, ensure `created` and `type: source` are set
6. **Add `## See Also`** at the bottom with at least 2 verified `[[wikilinks]]` to existing pages (entities, concepts, related sources)

## Output

- The same file, edited in place
- A 1-line report: filename, # wikilinks added, # new candidate concepts noted

## Quality bar

- Every claim in the summary should trace back to the raw content (no hallucination)
- Every wikilink should resolve to an existing file (don't link into the void)
- If you couldn't find 2 valid wikilinks, the summary isn't connected enough — try harder before settling for fewer
