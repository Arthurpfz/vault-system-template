# Skill: Promote bookmarks

> The weekly cron job. Read new bookmarks, extract entities/concepts/learnings, write new wiki pages.

## Trigger phrases

"run the weekly promote" / "promote this week's bookmarks"

(In production this is a Sunday 04:00 cron, not a manual call. Skill is documented for clarity and for when you need to re-run a missed week.)

## Process

1. **Determine the window** — files in `wiki/sources/bookmarks/` with `created` newer than the last run (track in `wiki/log.md`)
2. **For each new source**:
   a. Read the source file (frontmatter + summary + raw content)
   b. Send to the model with the extraction prompt below
   c. Receive structured output: list of entities, concepts, learnings
3. **For each extracted item**:
   - Check if a wiki page already exists (search `wiki/entities/`, `wiki/concepts/`, `wiki/learnings/`)
   - If yes: append a new bullet to the page citing the new source
   - If no: create the page with frontmatter, a 1-paragraph summary, and a `Sources:` field listing the source wikilink
4. **Update `wiki/log.md`** — dated entry with counts (N sources processed, M new entities, K new concepts)

## Extraction prompt (sketch)

```
You are reading a source captured to a personal wiki.
Extract:
- Entities (people, companies, products) — proper nouns referenced
- Concepts (ideas, frameworks) — abstract ideas explored
- Learnings (takeaways) — actionable insights worth remembering

For each item, output:
- name (slug-safe)
- one-sentence summary
- confidence: extracted | inferred | ambiguous

Do NOT invent items. Only extract what's actually present.
```

## Confidence tagging

- `extracted` — directly stated in source
- `inferred` — implied but not stated
- `ambiguous` — possibly there, low confidence

Render in markdown as `[inferred]` / `[ambiguous]` suffix. `extracted` renders as nothing (it's the default).

This lets you `grep -rn "\[ambiguous\]" wiki/` later to audit low-confidence content.

## Quality bar

- Never invent entities or concepts not in the source
- Same-name items collapse — if "claude code" already exists, append, don't create a new page
- New pages start short. Aggressive growth happens via subsequent runs adding bullets, not via one fat first-write
- `Sources:` frontmatter must use real `[[wikilinks]]` — invalid links break the graph view
