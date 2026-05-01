# Architecture

## Diagram

```
                    ┌── Telegram bots ──────────────┐
                    │  URL bot      ← bookmarks,    │
                    │                 articles,     │
                    │                 YouTube       │
                    │  Voice bot    ← voice memos   │
                    │  Agent bot    ← queries       │
                    └───────────────┬───────────────┘
                                    ↓
                          ┌──────── n8n ────────┐
                          │  Bookmark Summary   │
                          │  Voice Notes → Vault│   ← nervous system
                          │  Vault Writer       │
                          │  Weekly Promote     │
                          └──────────┬──────────┘
                                     ↓
                          ┌─── Vault on VPS ────┐
                          │  wiki/sources/      │   ← source of truth
                          │  wiki/entities/     │      plain markdown
                          │  wiki/concepts/     │
                          │  wiki/learnings/    │
                          └──────────┬──────────┘
                                     ↕  Syncthing (~10s)
                          ┌──────────┴──────────┐
                          │  Mac vault          │   ← Obsidian opens here
                          └──────────┬──────────┘
                                     ↑
                          ┌──────────┴──────────┐
                          │  Agent (read-only)  │   ← answers via Telegram
                          │  vault-aware │ writer│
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

Four core workflows:

- **Bookmark Summariser** — receives URL → branches on tweet/article/YouTube → fetches content (fxtwitter / Jina Reader / supadata.ai) → summarises via OpenRouter → writes markdown via Vault Writer.
- **Voice Notes → Vault** — receives audio → Whisper transcription (Groq) → categorises via Claude (Todo / Project Idea / Other) → writes markdown + appends to master lists.
- **Vault Writer** — shared webhook. Validates path against an allow-list regex, SSHes to the VPS, writes the file. Path validation prevents traversal.
- **Weekly Promote** — Sunday 04:00 cron. Reads new bookmarks, asks Claude to extract entities/concepts/learnings, writes wiki pages with `[[wikilinks]]` back to sources.

n8n cloud or self-hosted both work. Cloud is fine for personal scale.

### Storage layer — VPS vault

Plain markdown on disk at `/opt/vault/`. The schema is in [docs/vault-schema.md](./docs/vault-schema.md). Source of truth lives on the VPS, not the Mac, so write workflows don't need the laptop online.

### Sync layer — Syncthing

VPS `/opt/vault/` ↔ Mac `~/.../vault/`. Real-time, ~10s latency. No git push, no manual sync. Syncthing handles `.git`, `.DS_Store`, and Obsidian workspace files via the ignore list so the two sides don't fight.

### Search — QMD

QMD ([Jam.dev](https://github.com/jam-dot-dev/qmd)) is installed both on the Mac (for human Obsidian use) and inside the agent container (for semantic search over the vault). Daily re-index cron at 04:00 keeps it fresh.

### Agent — Hermes (NousResearch)

The agent runs on the VPS, reads the vault read-only, and answers via its own Telegram bot. Two personalities:

- **vault-aware** — pure read. grep + QMD. Best for Q&A over the wiki.
- **vault-writer** — drafts new pages to a `vault-inbox/` folder mounted read-write. The vault itself stays read-only — you promote drafts manually after review. This avoids the agent silently rewriting your knowledge.

### Promotion — weekly cron

The wiki grows itself. Every Sunday, the promote job:

1. Reads new files in `wiki/sources/bookmarks/` and `wiki/sources/voice-notes/` since the last run
2. Sends them to Claude with a prompt to extract entities, concepts, and learnings
3. Writes the extracted items as new pages in `wiki/entities/`, `wiki/concepts/`, `wiki/learnings/`
4. Each new page has `[[wikilinks]]` back to its sources, so Obsidian's graph view actually has shape

## Cost shape

- VPS — pick your size (this runs comfortably on a $10/mo Hostinger box alongside other services)
- n8n — cloud paid tier or self-hosted free
- LLM — pay-per-use via OpenRouter. The weekly promote and the per-bookmark summariser are the main spenders. Bookmarks ~$0.001 each on cheap models.
- Syncthing — free
- QMD — free

There are no per-tool subscriptions. No paid Obsidian plugins. The total run-rate scales with how much you ingest.

## What this is not

- Not a content production system. This is for thinking, not publishing.
- Not turnkey. Six pieces have to talk to each other; getting them aligned takes a weekend.
- Not novel pieces. Every component is open source. The assembly is what's rare.
