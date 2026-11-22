# Skill: Query vault

> Answer a question by reading the vault. Read-only.

## Trigger phrases

"what did I save about X" / "find my notes on Y" / "according to my vault, ..."

## Process

1. **Decompose the question** into 2–3 search terms. Pick concrete nouns, not abstract phrases.
2. **For each term, search in parallel**:
   - `grep -rli "<term>" wiki/` — case-insensitive match across the wiki
   - Try synonyms and the slug form (`llm-wiki`, `llm wiki`). Plain grep over a few thousand markdown files is fast and never stale — no index to rebuild.
3. **Read the top hits** — open the actual files, not just the search snippets. Search results lie about context.
4. **Synthesise an answer** that:
   - Cites specific files: "From `wiki/llm-wiki-pattern.md`: ..."
   - Quotes short passages where useful (≤2 sentences each)
   - Notes contradictions if multiple sources disagree
   - Says "I don't have notes on this" when the vault doesn't cover it — never make up an answer

## Constraints

- **Read-only.** Do not write, edit, or create files in the vault during a query. If the user wants to capture something new, that's a different skill.
- **Cite or shut up.** Every claim should trace to a specific file. If you can't cite it, you didn't read it.
- **Resist the "summary" temptation.** The user usually wants specific quotes, not a paraphrase. Default to direct citation.

## When to escalate to a stronger model

Default to a fast, cheap model for vault queries. Escalate to a stronger model (Sonnet, Opus) when:

- The query requires multi-hop reasoning across 5+ sources
- The vault has contradictions that need resolving
- The user is asking for a synthesised concept page from raw sources

For routine "what did I save about X" — the cheap model is fine.
