# vault-system-template

> Architecture for an Obsidian knowledge vault that ingests itself. Bots capture, agents query, the vault grows on a weekly cron. No manual INBOX.

This repo is the schema, skill examples, and architectural reference for the system described in [A vault that ingests itself](https://arthurpfz.com/archive/stop-typing-second-brain).

If you bookmark or star this, that's the signal to release the actual workflow JSONs, bot code, and docker-compose templates. Ping me on [X](https://x.com/arthurpfz).

## What's here

```
vault-system-template/
├── README.md             ← this file
├── ARCHITECTURE.md       ← the diagram + components, in detail
├── docs/
│   ├── vault-schema.md   ← folder layout + frontmatter rules
│   ├── claude-md.md      ← the per-project CLAUDE.md pattern
│   └── three-patterns.md ← the three patterns worth stealing
├── skills/               ← markdown skills (composable agent workflows)
│   ├── ingest-source.md
│   ├── promote-bookmarks.md
│   ├── query-vault.md
│   └── lint-vault.md
└── LICENSE               ← MIT
```

## What's *not* here (yet)

- n8n workflow JSON exports (bookmark summariser, voice notes, vault-writer, weekly promote)
- Docker compose for the agent (Hermes / NousResearch)
- Telegram bot scaffolds
- Syncthing setup walkthrough
- QMD search container config

These exist and run in production. They'll land here once there's enough demand to justify the scrubbing pass (every workflow holds credentials and webhook IDs that need to be templated out).

## The shape of it

```
                Telegram bots ──→  n8n  ──→  Vault on VPS
                                              ↕  Syncthing
                                            Mac vault
                                              ↑
                                          Read-only agent
```

Bots write, humans browse. Capture is automated; reading is human. The "INBOX folder" doesn't exist.

## Quick read

- **[The article](https://arthurpfz.com/archive/stop-typing-second-brain)** — what the system does, why it's shaped this way, and the three patterns that hold it together
- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — components, sync, agent loop
- **[docs/vault-schema.md](./docs/vault-schema.md)** — folder structure, frontmatter, type conventions
- **[skills/](./skills/)** — example markdown skills

## License

MIT. Use it, fork it, build on it.

---

Built by [Arthur Pfalzgraf](https://arthurpfz.com).
