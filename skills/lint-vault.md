# Skill: Lint vault

> Periodic health check on the vault. Surface drift, broken links, stale content.

## Trigger phrases

"lint the vault" / "vault health check" / "find broken wikilinks"

## Process

Run these checks. Report counts and a per-issue list (or sample if many).

1. **Broken wikilinks** — `[[wikilink]]` that doesn't resolve to any file
   - `grep -roP '\[\[[^\]]+\]\]' wiki/` then check each target exists
   - Common cause: file renamed, link not updated
2. **Orphan pages** — files with no incoming links (suspicious for promoted content; OK for sources)
3. **Stale frontmatter** — files where `updated:` is older than the most recent body edit (rough — check git log if available)
4. **Hub gaps** — topics in `wiki/index.md` "By Topic" sections that have no inline `[[wikilinks]]` to actual pages
5. **Source pages without `## See Also`** — sources should always link out to ≥2 related pages
6. **Type/folder mismatch** — files in `wiki/concepts/` whose frontmatter says `type: entity`, etc.
7. **Ambiguous content** — files with `[ambiguous]` suffix from confidence tagging — list for manual review

## Output

A short report. Format:

```
Lint pass YYYY-MM-DD

Broken wikilinks (N):
- wiki/concepts/foo.md → [[bar]] (no file matches)
- ...

Orphan pages (N): ...
Stale frontmatter (N): ...
Hub gaps (N): ...
Sources missing See Also (N): ...
Type/folder mismatches (N): ...
Ambiguous flags (N): ...

Suggested fixes (manual):
1. ...
```

## Quality bar

- **Don't auto-fix.** Lint reports; humans decide. Auto-fixing wikilinks is how you accidentally rewrite half your wiki.
- **Don't list trivial issues.** If broken-wikilink count is in single digits, list each. If it's 200, list the first 20 + a count.
- **Schedule recurring passes.** A monthly lint catches drift before it compounds. Weekly is overkill.
