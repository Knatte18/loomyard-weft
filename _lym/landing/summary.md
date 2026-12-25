# Send stencil change counts, not every name, to the parent orch

A start or resume that puts a driver to work compares the run's stencil pins with the installed board copies.
The notice this sent to the parent orch named every changed stencil, more than 50 names after a lym update.

- The notice is now one line with the run's slug, the number of changed stencils, how many were changed by hand,
  and the command that lists them.
- No notice is sent when none was changed by hand, as after a lym update alone.
  The change is logged at Info, and the `start` or `resume` envelope still lists the names under `stencils_changed`.
- New verb `lym stencil changed <slug>` lists the stencils changed since that worktree's run started,
  each with a `by_hand` flag.
  It fails when the worktree is not on this machine or the run recorded no stencils at its start.

Closes #546

## Design notes

A copy counts as changed by hand when it is missing, or when its body no longer matches its own stamp.
Every copy the stencil store writes matches its stamp, so a `lym stencil sync` does not count as a hand change,
and neither does an edit back to the shipped default.

`ChangedPins` in `internal/stencilstore` now returns `ChangedPin` values that carry this flag.
`stencilcli` now imports `internal/shedrun` to read the run's pins, and `pattern/PATTERN-cli-cobra.md` records that.

## Merge danger

**Door:** two-way
**Blast radius:** loom
