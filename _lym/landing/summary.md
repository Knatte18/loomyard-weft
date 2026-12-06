# HEDDLE.md shows an entry that reaches several files once

`HEDDLE.md`, the overview heddle renders into the Bolt checkout, was laid out by file.
An entry aimed at `agents-file`, such as `lym-batching`, renders into both `CLAUDE.local.md` and `AGENTS.override.md`.
The overview therefore printed its whole text twice, in the "At a glance" table and in each file's section.
It looked as if heddle held one copy of the entry for Claude and another for Codex.

Now the overview shows each entry once:

- The "At a glance" table has one row per entry, its files named together in the "Lands in" cell,
  such as "`CLAUDE.local.md` and `AGENTS.override.md`".
- An entry that reaches more than one file gets one section, titled with every file it reaches, and its text appears there alone.
- An entry that reaches several prompts gets the same treatment, as one section for the sessions it reaches.

What renders into each worktree file does not change.
Only `internal/heddleengine/overview.go` changes, with its test and the package doc.

## Design decisions

- `overviewPlaces` groups entries by the set of file and prompt targets each reaches, where a shared target such as `agents-file`
  counts as the targets it renders into.
  A group is one section and its entries are its rows.
- Groups sort by their rows in the target table, a group whose rows begin another's coming first.
  A file's own entries therefore come just before the entries it shares with a later file.
  A file reached only through shared entries gets no section of its own: `## AGENTS.override.md` no longer appears alone.
- A group counts as a JSON object when every one of its targets is a JSON-object target.
  `entrySummary` and `placeReach` take that as a flag in place of one target.
  A group that mixes both kinds renders as text.
- `placeReach` writes one line per distinct delivery way in a group, files before prompts.

## To check by hand

- Render `HEDDLE.md` on a real Bolt checkout and read it once over:
  a shared entry such as `lym-batching` should appear once in the table and once as a section.
  The test pins this on a synthetic store, not on the shipped entries.

## Merge danger

**Door:** two-way
**Blast radius:** heddleengine
