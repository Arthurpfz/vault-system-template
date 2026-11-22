# Architecture

## Diagram

```
                    ┌── Telegram bots ──────────────┐
                    │  URL bot      ← bookmarks,    │
                    │                 articles,     │
                    │                 YouTube       │
                    │  Voice bot    ← voice memos   │
                    └───────────────┬───────────────┘
                                    ↓
                          ┌──────── n8n ────────┐
                          │  Bookmark Summary   │
                          │  Voice Notes → Vault│   ← nervous system
                          │  Vault Writer       │
                          │  Promote · Dream ·  │
                          │  Digest             │
                          └──────────┬──────────┘
                                     ↓
                          ┌─── Vault on VPS ────┐
                          │  wiki/<page>.md     │   ← source of truth
                          │  wiki/sources/      │      plain markdown
                          │  wiki/learnings/    │
                          └──────────┬──────────┘
                                     ↕  Syncthing (~10s)
                          ┌──────────┴──────────┐
                          │  Mac vault          │   ← Obsidian opens here
                          └─────────────────────┘

                          ┌─────────────────────┐
                          │  Claude Code on VPS │   ← questions, from
                          │  (grep over vault)  │      the phone
                          └─────────────────────┘
```

## Components

### Capture layer — Telegram bots

Two bots cover all input:

| Bot | Input | Path |
|---|---|---|
| URL bot | tweet, article, YouTube link | text or share-sheet → bot |
| Voice bot | voice memo | record in Telegram → bot |

Telegram is the lowest-friction capture surface available. No app to open, no folder to find. Share-sheet on phone, hold-to-record for voice. The bot replies with a confirmation + delete button so a wrong capture is one tap to remove.

### Routing layer — n8n

Core workflows:

- **Bookmark Summariser** — receives URL → branches on tweet/article/YouTube → fetches content (fxtwitter / Jina Reader / supadata.ai) → summarises via OpenRouter → writes markdown via Vault Writer. Text aimed at an AI (prompt injection) is stripped and the source is flagged so later jobs skip it.
- **Voice Notes → Vault** — receives audio → Whisper transcription (Groq) → categorises via Claude (Todo / Project Idea / Other) → writes markdown + appends to master lists.
- **Vault Writer** — shared webhook and the only write path for agents. Requires a token header, validates the path against an allow-list regex, SSHes to the VPS, writes the file.
- **Scheduled jobs** — n8n triggers three scripts on the VPS (see below) and alerts on failure.

Self-hosted n8n on the same VPS. Cloud works too.

### Storage layer — VPS vault

Plain markdown on disk at `/opt/vault/`. The schema is in [docs/vault-schema.md](./docs/vault-schema.md). Source of truth lives on the VPS, not the Mac, so write workflows don't need the laptop online.

### Sync layer — Syncthing

VPS `/opt/vault/` ↔ Mac `~/.../vault/`. Real-time, ~10s latency. No git push, no manual sync. Syncthing ignores `.git`, `.DS_Store`, and Obsidian workspace files so the two sides don't fight.

### Questions — Claude Code on the VPS

Claude Code runs on the same VPS and is reachable from the phone. It reads the vault with plain grep — no embeddings, no search index to keep fresh. At a few thousand markdown files, grep is fast enough and never stale.

An earlier version ran a separate agent with semantic search and its own Telegram bot. It ended up only running fixed scripts on a schedule, which n8n does better, so it was retired.

### Scheduled jobs — the wiki maintains itself

- **Promote (weekly, Sunday)** — reads new bookmarks, extracts entities, concepts and learnings, writes wiki pages with `[[wikilinks]]` back to sources. A subject gets its own page only once a second source mentions it. Uncertain extractions wait on a review page instead of going in.
- **Dream (nightly)** — deterministic sweep (broken links, hub index, `status:` backfill, overview stats, orphan pages), then a capped LLM pass over changed pages for cross-links and contradictions. Fills in stubs that several sources mention. Anything needing a human lands in `wiki/outputs/dream-review.md`.
- **Digest (weekly, Friday)** — a short Telegram summary of what changed and what needs a decision.

Every job exits non-zero on failure, and n8n turns that into an alert. A job that fails silently is worse than no job.

## Cost shape

- VPS — pick your size (this runs comfortably on a $10/mo Hostinger box alongside other services)
- n8n — self-hosted free
- LLM — pay-per-use via OpenRouter, one key, model chosen per job. The per-bookmark summariser and the scheduled jobs are the main spenders.
- Syncthing — free

There are no per-tool subscriptions. No paid Obsidian plugins. The total run-rate scales with how much you ingest.

## What this is not

- Not a content production system. This is for thinking, not publishing.
- Not turnkey. Several pieces have to talk to each other; getting them aligned takes a weekend.
- Not novel pieces. Every component is off the shelf. The assembly is what's rare.
