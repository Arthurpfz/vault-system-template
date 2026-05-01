# Three patterns worth stealing

These are the three things that make this system work. If you adopt nothing else, adopt these.

## 1. One home per fact

Every fact lives in exactly one place. Other places link to it.

| Layer | Lives in |
|---|---|
| **WHY** — decisions, roadmap, learnings | `vault/wiki/` |
| **HOW** — operational state per project | `<project>/CLAUDE.md` |
| **About YOU** — preferences, env, infra | Agent memory |
| **WHAT** — code | Git |

The test: *if this fact changes, how many files do I have to update?* If more than one, you've duplicated. Fix it before it grows.

This rule sounds obvious. It isn't. Most personal knowledge bases drift into duplication within months — the same architectural decision ends up half-stated in three READMEs and a Notion page, with no canonical version. The rule prevents that drift by making duplication a visible smell.

## 2. Bots write, humans browse

Capture is automated. Reading is human.

The minute capture has any friction — opening an app, choosing a folder, picking a category — you stop doing it. The well-known guides tell you to add a "five-minute morning capture" ritual. That ritual breaks the first time you have a busy morning. Then the system rots.

Telegram bots remove the friction:

- Share a tweet from your phone → bot summarises and files it
- Voice memo on a run → bot transcribes, categorises, files it
- Article on your laptop → share to bot → filed

The vault grows whether you "did your capture" today or not. Reading is still human — you open Obsidian when you want to think — but the system doesn't depend on your discipline.

## 3. Promote weekly

The wiki grows itself.

Every Sunday, a cron job reads new source files (bookmarks, voice notes), asks an LLM to extract entities/concepts/learnings, and writes them as new wiki pages with `[[wikilinks]]` back to sources.

```
Mon-Sat:  ingest → wiki/sources/   (raw captures pile up)
Sun 04:00: promote                  (LLM extracts; new pages appear)
Mon:      wake up, browse new pages (agent did the work overnight)
```

This is the loop that turns a notes folder into a thinking system. Without promotion, you have a pile of bookmarks. With it, you have an entity graph that grows whether you're paying attention or not.

The key constraint: promotion only writes *new* pages, never modifies existing ones (except to add `[[wikilinks]]` from new sources). This is a one-way ratchet — knowledge accumulates, never deletes itself. Manual lint passes handle deduplication separately.

## What these three have in common

All three remove a manual step from the loop. Capture, organisation, synthesis — each was a friction point in the local-vault pattern. Each is now automated.

What's left for the human: deciding what to think about. Which is the only thing worth keeping manual.
