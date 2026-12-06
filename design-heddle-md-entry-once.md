# HEDDLE.md shows an entry that reaches several files once, naming each file

`heddle-md-entry-once` · Task · enhancement, heddle · starting · Worktree-Create

Depends on: [`heddle-shipped-tighten`](design-heddle-shipped-tighten.md)

## Seen (operator, 2026-12-06)

`HEDDLE.md`, the overview heddle renders into the Bolt checkout, is laid out by file.
An entry aimed at `agents-file`, such as `lym-batching`, renders into both `CLAUDE.local.md` and `AGENTS.override.md`,
so the overview prints its whole text twice, in its "At a glance" table and in each file's section.
Read as a whole, it looks as if heddle holds two copies of each such entry, one for Claude and one for Codex.

## Decision (operator, 2026-12-06)

- `HEDDLE.md` shows each entry once.
  An entry whose target renders into more than one file gets one section naming every file it reaches,
  such as "`CLAUDE.local.md` and `AGENTS.override.md`", and its text appears there alone.
- The "At a glance" table lists each entry on one row, its files named together.
- What renders into each worktree file does not change.
