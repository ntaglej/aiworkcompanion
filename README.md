---
type: guide
title: AI Work Companion - README
description: Front page of the AI Work Companion repository - what it is and where to start
tags: [ai-work-companion, readme]
created: 2026-12-11
updated: 2026-12-11
---

# AI Work Companion

A way of working with AI agents (Claude Code, Antigravity, Codex, ...) on top of an Obsidian vault:

- **The vault is the agent's long-term memory.** Notes, daily logs, project knowledge and a change log live in plain Markdown.
- **OKF (Open Knowledge Format v0.2) keeps it readable** by people and agents: YAML frontmatter on every note, an `index.md` per folder, a `log.md` for structural changes.
- **One agent-neutral rulebook.** The vault's `AGENTS.md` holds the rules; agent-specific files (such as `CLAUDE.md`) only point to it.
- **Personal skills hold repeatable procedures**, each in its own folder with a fixed layout (`SKILL.md`, `RUN-LOG.md`, `scripts/`, `data/`, `pendings/`, `templates/`, `others/`).
- **Sessions end with housekeeping:** log the session, refresh the vault overview, check OKF, and suggest skill updates for approval.

## Start here

| Document | Read it if you want to... |
|---|---|
| [Installation Guide](Installation%20Guide.md) | Set the whole thing up on a new Windows computer: software, vault sync, skills, agents, verification |
| [AI Operating Manual](AI%20Operating%20Manual.md) | Know how an agent must behave in this setup. Point your agent at this file |

## What is not in this repository

The `kit/` folder (a zip with the actual skills and global instructions) holds machine-specific paths and run logs, so it stays in the private vault and is excluded by `.gitignore`. The guide explains what it contains and how it is used.

## Requirements in short

Obsidian (+ Obsidian Sync to share between computers), PowerShell 7, Python 3.13, Git, and at least one AI agent that can read files and run commands.
