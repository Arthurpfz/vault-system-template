# The per-project `CLAUDE.md` pattern

`CLAUDE.md` is Claude Code's startup context file. When you run `claude` inside a project directory, every conversation gets that file as permanent context. Without one, Claude treats your repo like any random folder. With one, it knows the schema, the conventions, and your role expectations.

This system has CLAUDE.md files at three levels:

| Level | Location | Purpose |
|---|---|---|
| **Global** | `~/.claude/CLAUDE.md` | About YOU — communication style, hard rules, preferences |
| **Portfolio** | `Projects/CLAUDE.md` | Documentation layout for the whole portfolio |
| **Per-project** | `<project>/CLAUDE.md` | Operational state for one project |

## The documentation layout rule

Each fact has *one* home. The other places link to it. The rule:

| Layer | What lives here | Where |
|---|---|---|
| **WHY** — decisions, architecture, roadmap | Vault wiki pages | `vault/wiki/` |
| **HOW** — operational state for one project | That project's `CLAUDE.md` | `<project>/CLAUDE.md` |
| **About YOU** — preferences, infra, env quirks | Auto-memory | `~/.claude/.../memory/` |
| **WHAT** — code | Git | local + GitHub |

If a fact appears in two files, one of them links to the other. Never copy decision logs, roadmaps, or specs across files.

## What goes in a per-project CLAUDE.md

A per-project file should be **thin**. It's the lobby; the vault is the building. Include:

- Current operational state (what's deployed, what's connected, what's running)
- One-line pointers to specs and decision pages elsewhere
- Credentials *referenced* (by name and ID, never by value)
- Recent decisions with dates

What doesn't go in:

- Long decision logs (those go in `vault/wiki/decisions.md`)
- Roadmap (goes in `vault/wiki/roadmap.md`)
- General "how to use Claude Code" — that's for the global file

## Example skeleton

```markdown
# <Project> — one-line description

> One-paragraph blurb describing what this is and why it exists.

## Current state

- What's deployed where
- Active credentials (by name)
- Last verified: YYYY-MM-DD

## Architecture

Short flow diagram or 5-bullet description. Link out to longer docs.

## Credentials

| Name | Type | ID |
|---|---|---|
| Bot token | telegramApi | `cred_xxx` |

(Never the secret value — always the credential ID and storage location.)

## Operations cheatsheet

- Pause: ...
- Resume: ...
- Inspect: ...
- Edit workflow: ...

## Decision log

- **YYYY-MM-DD** — short note on what changed and why
```

## Cross-project specs

Some pieces of infra are shared (a vault writer, a webhook runner, a deploy hook). Those get a single `*-SPEC.md` file in the most-relevant project, and every other project links to it.

Example: `Relay/vault-writer-SPEC.md` is the only Vault Writer spec. `vault/CLAUDE.md`, `Relay/CLAUDE.md`, and the bookmark project's `CLAUDE.md` all reference it. If the spec changes, exactly one file gets updated.

## Why this matters

Without the layout rule, decision logs fork. The same architectural decision ends up in three CLAUDE.md files with three different versions. Six months later you don't know which is current.

With the rule, there's one `vault/wiki/decisions.md`, dated entries, most-recent first. Every project's `CLAUDE.md` is short and current. The agent reads exactly what it needs and nothing else.
