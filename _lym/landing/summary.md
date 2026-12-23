# Say in gate output what agents had to rerun to learn

Three outputs left an agent guessing, and each cost an extra run to work out.

Closes #519
Closes #516
Closes #532

## Cost findings name their baseline

A cost finding from `lym gate test` now says, for each rise, on which machine, at which landing commit and on which day
the baseline was measured, and what the newest landing measured of the same figure.
That lets a reader tell the change's own share of a rise from what the parent branch already carries.
A CPU time is compared only with a landing measured on the run's own machine.
When no landing figure is recorded, the finding says how the parent branch's session measures one.

To support this, each package baseline records three new keys:
`counts_source` (per judged count), `cpu_source` (per machine) and `landed` (the newest landing's measurement per machine).
A baseline recorded before this change names no source for its counts until a landing lowers them,
and a CPU time from before it names no day until a landing lowers it.
Where a cost finding and the budget line say the branch lacks a landing,
they now say that it lowered a cost baseline of the package, not necessarily the one that rose.

## Passing test output and tiers without targets

The `lym gate test` help now says that a tier taking no targets selects tests by a filter after `--`,
and that vstest shows a passing test's output only with `--logger "console;verbosity=detailed"` there.
The refusal of targets that no tier takes names the same logger words for a vstest tier.
No separate flag for showing that output was added.

## The plan check waits longer and says when it is weaker

The type load behind `caller-uncovered` and `delete-before-reference` waited one minute for a gate slot.
In `lym loom` it now waits up to the calling role's keep-warm cap, or the default await cap for a role that has none.
The loads of one `validate-plan` or `join-parts` call share that wait.
A run's own plan checks get the same bound for each load.

When the load fails, gets no slot or returns no type information,
the plan now carries an informational `reference-scan-only` finding, so a pass by the import-path scan alone is visible.
A load that returns no type information was not treated as a failure before.

The plan stencils now give these calls a 10-minute or engine foreground timeout, to cover the longer wait,
and the plan format block says to rerun once on `reference-scan-only` and then go on.

## Check by hand

- One source recorded for all four judged counts would name the wrong measurement for a count that was set earlier.
  Check that `CountsSource` in `internal/gateslot/baseline.go` and `riseOrigins` in `internal/gatecli/ratchet.go`
  name each count's own measurement.

## Merge danger

**Door:** two-way
**Blast radius:** gate
