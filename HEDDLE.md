# Heddle

What heddle delivers to every worktree and session in this hub, and the file beside this one that shows each part.
lym rewrites these files whole at every heddle write; change an entry with `lym heddle set`, never a file.
Each section names one file and lists the entries that feed it in render order, each with its order within its source.
Two targets are shared: `agents-file` lands in both agent files, and `agents-prompt` in the prompt of every Claude and Codex session.

Sources:

- **repo** — this hub's `heddle.json`; yours to change.
- **lym** — shipped with lym; change it only through an override (`lym heddle set --layer lym`).
- **lym, overridden** — shipped with lym, its text replaced by this hub's override.
- **derived** — rendered from this hub's config, such as `agents.yaml`.

An entry marked with a glob renders only where the repository tracks a file matching it.

## `AGENT-FILES.md`

What a worktree's `CLAUDE.local.md` and `AGENTS.override.md` receive.

| Order | Source | Entry | Lands in | What it does |
|---|---|---|---|---|
| 10 | lym | `lym-batching` | `CLAUDE.local.md` and `AGENTS.override.md` | Batch your calls |
| 20 | lym | `lym-plan-edits-before-gate` | `CLAUDE.local.md` and `AGENTS.override.md` | Make every round of edits in this order |
| 30 | lym | `lym-shell-directory` | `CLAUDE.local.md` and `AGENTS.override.md` | Keep the shell where it started |
| 40 | lym | `lym-notebooks` | `CLAUDE.local.md` and `AGENTS.override.md` | Edit a Jupyter notebook only when your task names it (only where the repository tracks `*.ipynb`) |
| 50 | lym | `lym-quotes` | `CLAUDE.local.md` and `AGENTS.override.md` | Quote word for word |

## `SESSION-PROMPTS.md`

What lym appends to the prompt of every Claude and Codex session at its launch.

No entry reaches it.

## `ORCH.md`

What an orch session reads at its launch: the entries aimed at `orch-prompt`, then the orch role and its side files.

| Order | Source | Entry | Lands in | What it does |
|---|---|---|---|---|
| 200 | lym | `lym-orch-rules` | System prompt of every orch session | Orch rules |
| 300 | lym | `lym-glossary` | System prompt of every orch session | lym's core glossary |
| 900 | **repo** | `nicknames` | System prompt of every orch session | Nicknames |
| 950 | **repo** | `user-notes` | System prompt of every orch session | Notes of type `user` |
| 1000 | **repo** | `orch-rules` | System prompt of every orch session | Orch rules for the loomyard hub |

## `BOARD-POLICY.md`

The `board-policy` skill as a worktree receives it: lym's policy, then this hub's rules.

| Order | Source | Entry | Lands in | What it does |
|---|---|---|---|---|
| 400 | lym | `lym-board-policy` | `.claude/skills/board-policy/SKILL.md` | What it covers |
| 900 | **repo** | `nicknames` | `.claude/skills/board-policy/SKILL.md` | Nicknames |
| 950 | **repo** | `user-notes` | `.claude/skills/board-policy/SKILL.md` | Notes of type `user` |

## `CLAUDE-SETTINGS.md`

What heddle merges into a worktree's `.claude/settings.local.json`.

| Order | Source | Entry | Lands in | What it does |
|---|---|---|---|---|
| 100 | lym | `lym-no-attribution` | `.claude/settings.local.json` | `attribution` |
| 110 | lym | `lym-plugins` | `.claude/settings.local.json` | `enabledPlugins`, `extraKnownMarketplaces` |
| 120 | lym | `lym-tool-deny` | `.claude/settings.local.json` | `permissions` |
| 130 | lym | `lym-session-scope` | `.claude/settings.local.json` | `disableBundledSkills`, `disableClaudeAiConnectors`, `disableWorkflows` |
| 140 | lym | `lym-prompt-suggestion-off` | `.claude/settings.local.json` | `promptSuggestionEnabled` |
| 200 | derived | `lym-agent-defaults` | `.claude/settings.local.json` | `effortLevel`, `env` |
