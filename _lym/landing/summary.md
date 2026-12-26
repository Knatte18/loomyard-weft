# Halt an evaluation run whose branch changes a repository path

A run of the `evaluation` profile is told to change no file and commit nothing, but nothing checked it.
The profile runs no code review, so a commit the evaluator made would have landed unreviewed.

## What changes

- The darn recipe has a new row, `No-Change-Check`, between `Dossier-File` and `PR-Review`.
  It halts the run when the task branch changes any repository path against its branch point.
  The reason names the paths and the way forward: commit their removal on the task branch, then run `lym loom resume`.
- The row runs only with the new setting `darn.no_change` on, which defaults to off.
- The `evaluation` profile turns `darn.no_change` on.
  It also empties `darn.report_dir`, so a hub that sets that directory does not ask the writer to commit a report
  that the new row would then halt on.

## Design notes

- `darn.no_change` is its own setting because the existing halt on changed paths is in `Dossier-File`,
  which runs only with `darn.dossier` on.
- The setting is open to the local config layer, since that is where a run profile's values land.
- The writer's prompt is the same with the setting on or off.
- The check sees the commits made before the landing rows.
  A commit made later, such as one by `Finalize`'s fixer, is not checked.

## To check by hand

- The `evaluation` profile in `internal/runprofile/template.yaml` must not inherit a hub's `darn.report_dir`,
  or the writer is asked for a commit that `No-Change-Check` halts on.
  On a hub that sets that directory, run an evaluation and check that its writer is asked for no report file.
- A hub that has edited its own `evaluation` profile may not receive the two new values from the template.
  Check that its profile sets `darn.no_change`.

## Merge danger

**Door:** two-way
**Blast radius:** darn
