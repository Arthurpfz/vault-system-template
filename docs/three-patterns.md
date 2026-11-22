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

## 3. Jobs maintain, humans review

The wiki grows and cleans itself.

```
Mon-Sat:   ingest → wiki/sources/    (captures pile up)
Nightly:   dream                     (fix links, index, orphans, fill stubs)
Sunday:    promote                   (LLM extracts; new pages appear)
Friday:    digest                    (what changed, what needs you)
```

**Promote** reads new sources, extracts entities/concepts/learnings, and writes them as wiki pages with `[[wikilinks]]` back to sources. Two guards keep it from flooding the wiki:

- **Page on second mention.** A subject seen once waits in a mentions file. It gets a page only when a second source names it. One-off names stop piling up as empty stubs.
- **Uncertain items wait for review.** Anything the model tags `ambiguous` goes to a review page instead of the wiki.

**Dream** is the nightly upkeep: broken links, hub index, overview stats, orphan detection, then a capped LLM pass for cross-links and contradictions. It fills in stubs that several sources mention, using only those sources.

**Digest** is the weekly summary to your phone: what changed, what's waiting on a decision.

This is the loop that turns a notes folder into a thinking system. Without it, you have a pile of bookmarks. With it, you have an entity graph that grows and stays tidy whether you're paying attention or not.

The human's job shrinks to one thing: clearing the review pages. Jobs never resolve a judgment call on their own.

## What these three have in common

All three remove a manual step from the loop. Capture, organisation, synthesis — each one used to be friction. Each is now automated.

What's left for the human: deciding what to think about. Which is the only thing worth keeping manual.
