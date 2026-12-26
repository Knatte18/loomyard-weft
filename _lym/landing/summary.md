# Halt an evaluation run whose branch changes a repository path

A run on the profile `evaluation` is told to change no file and commit nothing, but nothing checked it.
The profile runs no Code-Review round, so a commit the evaluator made would have landed unreviewed.
Such a run now halts before it lands.

## What changes

- **New darn setting.** `darn.no_change`, off by default, is for a run that may change no file of the repository.
  The profile `evaluation` sets it.
- **New row in the darn recipe.** `No-Change-Check` stands between `Dossier-File` and `PR-Review` and runs only with the setting on.
  It compares the task branch with its branch point.
  When any repository path differs, it halts the run, names every changed path,
  and says to commit the removal of those changes and run `lym loom resume`.
  It spawns no agent.

## Decisions to know

- The check is the last row before the landing rows, so it also sees commits made by a row after the writer.
  It does not cover what `Finalize` does itself, such as its merge of the parent and the fixes to that merge.
- It judges the net difference, so a branch whose commits cancel each other out passes.
- The setting can be changed in a pair's local config, because a run profile's values are written there.
- `darn.no_change` leaves the writer's prompt as it is: the instruction to change no file stays in `lym board policy evaluation`.
- `Dossier-File` keeps its own check of the branch, and both rows read the changed paths through one function.

## Tests

No new test function or test file.
`TestNewDarn_Routing` now covers when the row runs, that it passes an unchanged branch, and that it halts a changed one.

## To check by hand

- No test runs the row against a real git branch: the one that reads the branch, `taskChangedPaths` in `internal/loomcli/darnwiring.go`,
  is the code `Dossier-File` already used, moved into a function.
- A hub gets the profile's new value at its next config reconcile, unless its own `evaluation` profile was edited.
  An evaluation already started keeps the settings it started with and is not checked.

## Merge danger

**Door:** two-way
**Blast radius:** darn
