# HEDDLE.md shows an entry that reaches several files once

`HEDDLE.md`, the overview of every heddle entry in the Bolt checkout, was laid out per file.
An entry aimed at the shared `agents-file` target renders into both `CLAUDE.local.md` and `AGENTS.override.md`,
so the overview printed its whole text twice and gave it a table row per file.
Read as a whole, it looked as if heddle held two copies of each such entry, one per agent family.

## What changes

- `internal/heddleengine/overview.go` groups entries by the set of files and prompts each reaches, instead of by each one.
  Each set gets one section, titled with every place it reaches, such as "`CLAUDE.local.md` and `AGENTS.override.md`",
  and an entry's text shows in that section alone.
- The "At a glance" table lists each entry on one row, its files named together.
- A shared prompt entry (`agents-prompt`) gets one section titled "System prompt of every claude session and every codex session".
- Sections keep table order: a file's own entries come first, then the entries it shares with a later file,
  so `CLAUDE.local.md`'s own section is followed by the shared one.
  `AGENTS.override.md` gets a section of its own only when an entry aims at it alone.

What renders into each worktree file is unchanged: only the overview's layout moves.

## Design decisions

- A place set's reach line names each distinct delivery once, so two plain files share one "Rendered at every worktree's anchor." line
  and two prompts share one "Appended to the system prompt of …" line.
- A JSON-object entry can only aim at JSON-object targets, so a place set is either all text or all object, and the object fold reads its first target.

## Tests

`TestRenderOverview` now pins the shared entry's single row and section, its position right after `CLAUDE.local.md`'s own section,
a shipped `agents-file` entry shown once, the absence of a separate `AGENTS.override.md` section,
and an `agents-prompt` entry's combined row and section.

## Merge danger

**Door:** two-way
**Blast radius:** heddle
