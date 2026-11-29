# Research: which settings the Bolt README should show

Adds `docs/research/bolt-readme-settings-study.md`, a read-only study of which hub, beam and machine settings
the Bolt README should show, and its line in the research index.
No code or config changes.

The report's findings:

- Today the README shows only `beam.autonomy` and `beam.pull_request`.
- It proposes a `## Settings` table in the README header, one row for the root and each open beam,
  adding the window placement mode in force and `beam.max_runs`,
  with `gate.slots`, the default recipe and the default run profiles shown once.
  A sample is rendered from the current values.
- No `lym config` write renders the board, so the build also needs a re-render after a write to a shown key.
- A worktree's `beam.yaml` starts as a copy of its parent's,
  so a later change on the prime does not reach worktrees that hold their own copy of a key.
- The added cost is a few more config file reads per render, with no new process. No timing was measured.

The build itself is left for a follow-up.

## Merge danger

**Door:** two-way
**Blast radius:** docs
