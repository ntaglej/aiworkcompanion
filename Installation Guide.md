---
type: guide
title: AI Work Companion - Installation Guide
description: Agent-neutral, step-by-step setup of the vault, AI agents, skills, folder structure and OKF workflow on a new Windows computer
tags: [ai-work-companion, setup, install, okf, skills, agents]
created: 2026-12-11
updated: 2026-12-11
---

# AI Work Companion: Installation Guide

Written 2026.W50 (11 Dec 2026) from the working setup on my first laptop. Follow it top to bottom on a new computer. It works with any AI agent that can read files and run commands (Claude Code, Antigravity, Codex, ...). How the agent behaves once installed is in [AI Operating Manual](AI%20Operating%20Manual.md).

## 0. What you are building

| Layer | What it is | Where it lives |
|---|---|---|
| **Vault** | Obsidian vault: notes, daily log, project knowledge. The agent's long-term memory. | `<VAULT>` = e.g. `C:\Users\<you>\Documents\<VaultName>` |
| **OKF format** | Open Knowledge Format v0.2: YAML frontmatter on every note, an `index.md` per folder, `log.md` change log. Readable by people and agents. | Inside the vault (`OKF_QUICK_REFERENCE.md`) |
| **Vault rulebook** | `AGENTS.md` at the vault root: folders, note conventions, skills, privacy rules. One file for every agent. | `<VAULT>\AGENTS.md` (`CLAUDE.md` only imports it) |
| **Global instructions** | Per-machine file each agent loads every session: environment, where work lives, skill rules. Same text for every agent. | Kit: `global\AGENTS.md` → each agent's global file (section 4) |
| **Personal skills** | Repeatable procedures, one folder each (`vault-okf`, `add-tool`, ...) in the shared `SKILL.md` format. | Each agent's skills folder (section 4) |
| **Housekeeping scripts** | `update_vault_overview.ps1` (writes `Vault Overview.md`), `check_okf.py` (read-only OKF checker in the `vault-okf` skill). | Vault root / skill `scripts\` |
| **Connectors (optional)** | MCP servers or account connectors: Atlassian, internal company apps, Google Calendar, Gmail, Drive. | Agent account or agent config |

`~` means your user folder, e.g. `C:\Users\<you>`.

## 1. Decide before you start

- [ ] **Which vault content belongs on this computer.** The vault may hold work projects with customer information and private personal folders (e.g. health data). On a personal laptop you may not want customer data; on a work laptop you may not want health data. Options: one vault everywhere, or Obsidian Sync's selective sync / a separate work vault. Decide first, then sync.
- [ ] **Which agents and accounts.** Company connectors (internal apps, Atlassian) come with the company account of each agent. A personal account will not have them.
- [ ] **Same Windows username?** If the user folder differs from the first computer's, fix hard-coded paths in step 6.

## 2. Install the software

| Tool | Why | Check it works |
|---|---|---|
| **Obsidian** + Obsidian Sync subscription | Vault editor and sync between computers | Open Obsidian, sign in |
| **PowerShell 7** (`winget install Microsoft.PowerShell`) | Runs `update_vault_overview.ps1` | `pwsh --version` |
| **Python 3.13** (`winget install Python.Python.3.13`) | Runs `check_okf.py` (standard library only) | `python --version` |
| **Git for Windows** | Several agents use Git Bash on Windows | `git --version` |
| **Node.js LTS** (optional) | Needed by some agent CLIs and MCP servers | `node --version` |
| **At least one AI agent** | Claude Code, Antigravity, Codex, ... | Start it and sign in |

## 3. Bring the vault over

1. In Obsidian: **Open folder as vault**, create `C:\Users\<you>\Documents\<VaultName>` (keep the same path if you can).
2. **Settings → Sync** → connect to your remote vault. Apply the selective-sync choice from step 1.
3. Wait until sync finishes. Check that `AGENTS.md`, `CLAUDE.md`, `index.md`, `log.md`, `update_vault_overview.ps1` and `AI Work Companion/kit/ai-work-companion-kit.zip` are present.
4. Optional Obsidian plugins used on the first laptop: Smart Connections, Local GPT, AI Providers, Excalidraw (synced if "Sync community plugins" is on).

Obsidian Sync does not sync dot-folders other than `.obsidian`, so nothing in this setup depends on hidden vault folders.

## 4. Install skills and global instructions for each agent

The kit zip in the vault holds a snapshot of:

```
ai-work-companion-kit.zip
├── skills\vault-okf\   SKILL.md, RUN-LOG.md, scripts\check_okf.py, data\, pendings\, templates\, others\
├── skills\add-tool\    SKILL.md, RUN-LOG.md, templates\template.md, scripts\, data\, pendings\, others\
└── global\AGENTS.md    global instructions (same text for every agent)
```

Where each agent looks (checked 2026.W50; these paths changed during 2026, so **confirm in the agent's current docs**):

| Agent | Global instructions file | Personal skills folder | Reads vault `AGENTS.md`? |
|---|---|---|---|
| Claude Code | `~\.claude\CLAUDE.md` | `~\.claude\skills\` | Through vault `CLAUDE.md` (`@AGENTS.md` import) |
| Codex | `~\.codex\AGENTS.md` | `~\.agents\skills\` (some builds `~\.codex\skills\`) | Yes, when opened in the vault |
| Antigravity | `~\.gemini\AGENTS.md` or `~\.gemini\GEMINI.md` | `~\.gemini\config\skills\` (older builds `~\.gemini\antigravity\skills\`) | Yes, when opened in the vault |
| Other agents | Its global rules/instructions file | Its skills folder, if it supports skills | Tell it to read `<VAULT>\AGENTS.md` first |

In PowerShell, set the two paths for your agent from the table, then run:

```powershell
$Vault       = "$HOME\Documents\<VaultName>"
$GlobalFile  = "$HOME\.codex\AGENTS.md"     # ← this agent's global instructions file
$SkillsDir   = "$HOME\.agents\skills"       # ← this agent's personal skills folder
$Kit         = "$env:TEMP\ai-kit"

Expand-Archive "$Vault\AI Work Companion\kit\ai-work-companion-kit.zip" -DestinationPath $Kit -Force
New-Item -ItemType Directory -Force $SkillsDir, (Split-Path $GlobalFile) | Out-Null
Copy-Item "$Kit\skills\*" $SkillsDir -Recurse -Force
if (Test-Path $GlobalFile) { Copy-Item $GlobalFile "$GlobalFile.bak" }
Copy-Item "$Kit\global\AGENTS.md" $GlobalFile
```

Repeat for each agent you use. Then edit the global file's **Where my work lives** section to keep only folders that exist on this computer.

**One source of truth on a machine.** With several agents, avoid drifting copies: keep the real skills in one agent's folder and link the others with directory junctions, e.g.
`New-Item -ItemType Junction -Path "$HOME\.agents\skills\vault-okf" -Target "$HOME\.claude\skills\vault-okf"`.

## 5. Open the agent in the vault

Start each agent with the vault as its working folder (or workspace). It then reads the vault rulebook automatically: `AGENTS.md` directly, or through `CLAUDE.md` for Claude Code. If an agent reads neither, start the session with: "Read `<VAULT>\AGENTS.md` and `AI Work Companion\AI Operating Manual.md` and follow them."

## 6. Fix paths if the username differs

These files hard-code the first computer's user folder:

| File | What to change |
|---|---|
| `<VAULT>\update_vault_overview.ps1` | `$VaultRoot` default, or always pass `-VaultRoot <path>` |
| `<skills>\vault-okf\scripts\check_okf.py` | `VAULT = r"..."`, or always pass `--vault <path>` |
| `<skills>\vault-okf\SKILL.md`, `<skills>\add-tool\SKILL.md` | Vault path |
| The global instructions file | Vault path and work folders |

If the two laptops use different usernames, prefer passing `-VaultRoot` / `--vault` over editing the vault script, because the vault script syncs back to the other laptop.

## 7. Connectors (optional)

- Account connectors (e.g. claude.ai connectors such as Atlassian, Google Calendar or internal company apps) come from the agent account: sign in from the agent (Claude Code: `/mcp`).
- MCP servers configured locally must be added to each agent's own config.
- Test: "what's on my calendar Monday", or a read-only query in a company app.
- Jira/Atlassian scripts read credentials from `.env` files. Never copy `.env` files through the vault; recreate them on each computer.

## 8. Verify the install

```powershell
pwsh -NoProfile -File "<VAULT>\update_vault_overview.ps1" -DryRun
python -I "<skills>\vault-okf\scripts\check_okf.py"
```

- [ ] The script prints a `Done.` line (dry run writes nothing).
- [ ] The checker prints `Total issues: 0`, or a short list you understand.
- [ ] In each agent, opened in the vault: "what are the vault rules and which skills do you have?" names the rulebook, `vault-okf` and `add-tool`.
- [ ] "take a note: install test" adds an entry to today's daily note.
- [ ] "wrap up the session" runs: log → script → checker → skill-update table.

## 9. Keep both computers in step

| What | How it syncs |
|---|---|
| Vault notes, rulebook, scripts, this guide | Obsidian Sync (automatic) |
| Skills and global instructions | **Not automatic.** Ask the agent to "refresh the AI Work Companion kit" where you changed a skill; it rebuilds the zip in the vault. On the other computer, repeat step 4. |
| Account connectors | Agent account (automatic once signed in) |
| Agent memory (e.g. Claude Code `~\.claude\projects\...\memory\`) | Not synced; each agent and computer builds its own. Anything that matters long term goes in the vault. |
| `.env` credentials | Never synced; recreate per computer |

Each skill has its own `RUN-LOG.md`. If both computers run a skill, their logs differ: when refreshing the kit, merge `RUN-LOG.md` and `pendings\PENDINGS.md` entries by date instead of overwriting.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `pwsh` not found | Install PowerShell 7, or run the script with `powershell -File` |
| Checker flags many notes on a fresh vault | Sync not finished, or selective sync excluded folders. Wait, then re-run |
| Agent ignores the skills | Wrong skills folder for that agent/version; see section 4 and its docs |
| Agent edits private folders or `.obsidian` | It did not read `AGENTS.md`; open it in the vault folder or tell it to read the rulebook first |
| Paths point to the first computer's user folder | See section 6 |
