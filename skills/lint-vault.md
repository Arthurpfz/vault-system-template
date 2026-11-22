# Skill: Lint vault

> Health check on the vault. Surface drift, broken links, stale content.

In production the deterministic part of this runs every night as the dream job (see [ARCHITECTURE.md](../ARCHITECTURE.md)). Keep this skill for on-demand passes.

## Trigger phrases

"lint the vault" / "vault health check" / "find broken wikilinks"

## Process

Run these checks. Report counts and a per-issue list (or sample if many).

1. **Broken wikilinks** — `[[wikilink]]` that doesn't resolve to any file
   - `grep -roP '\[\[[^\]]+\]\]' wiki/` then check each target exists
   - Common cause: page renamed, link not updated
2. **Orphan pages** — files with no incoming links (suspicious for promoted content; OK for sources)
3. **Stale frontmatter** — files where `updated:` is older than the most recent body edit (rough — check git log if available)
4. **Hub gaps** — hub pages in `wiki/index.md` that link to nothing, or hubs that exist but aren't listed
5. **Source pages without `## See Also`** — sources should always link out to ≥2 related pages
6. **Missing `type:` or `status:`** — flat pages carry their kind in frontmatter, so a missing field means an unclassified page
7. **Pending review** — items waiting in `wiki/outputs/*-review.md`

## Output

A short report. Format:

```
Lint pass YYYY-MM-DD

Broken wikilinks (N):
- wiki/foo.md → [[bar]] (no file matches)
- ...

Orphan pages (N): ...
Stale frontmatter (N): ...
Hub gaps (N): ...
Sources missing See Also (N): ...
Missing type/status (N): ...
Pending review (N): ...

Suggested fixes (manual):
1. ...
```

## Quality bar

- **Only auto-fix the mechanical.** Backfilling a `status:` field is safe. Retargeting a wikilink or merging pages is a judgment call — report it, let a human decide.
- **Don't list trivial issues.** If broken-wikilink count is in single digits, list each. If it's 200, list the first 20 + a count.
- **Run it nightly, cheaply.** The deterministic checks cost nothing; cap the LLM part to pages that changed.
