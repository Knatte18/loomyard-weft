# Keep an empty landing's change description and always report the landing

A run whose landing changed no file of its parent branch used to end done in silence.
Finalize recorded the landing as empty, but the run's change description stayed only in the records worktree's `_lym/landing/summary.md`, which Worktree-Teardown deletes.
Dobby sent its landing line only when `beam.land_notice` read on.
A study run that wrote its whole report into the description and committed no file therefore lost the report, and the parent session got no word that nothing had landed.

## What changes

- **Finalize keeps the description.**
  When the landed diff is empty, `recordLanding` copies the change description into the run's kept directory as `_lym/kept/description.md` (`shedrun.KeepDescription`, path from `shedrun.KeptDescriptionRel`).
  The kept directory is tracked and staged by the run's status commit, so the copy reaches the run's records and outlives teardown.
  A failed copy is logged at Warn and never changes the landing's verdict, like the other landing records `recordLanding` writes.
- **Dobby always reports an empty landing.**
  `rememberRuns` now owes an empty landing's line whatever `beam.land_notice` reads, the same way it already does for a landed motif run's Sketch line.
  The line is classed as a hand-back, so it always wakes the parent session and is never batched.
  It names where the description is kept: `RunView.KeptDescription`, which `battencli` fills from `shedrun.KeptDescriptionRel` when the landed-commit file marks the landing empty.
- The package docs of `dobbyengine`, `shedrun`'s kept directory, `lymdirs.KeptDirName`, `landingshed.Deps.KeptDir` and the `beam.land_notice` template comment and key docs now describe the new behaviour.

## Design decisions

- The fix reports the empty landing and keeps the report, but does not halt the run at Describe or PR-Review.
  A run can land empty for a legitimate reason, such as work that the parent already holds.
  Halting every such run would turn a case Finalize already handles into a stop that the parent has to resolve by hand.
  Keeping the description makes the loss impossible either way.
  The notice tells the parent where to find the kept description.
- Dobby only learns of the landing once the run is past its Land row, which can be after teardown has started.
  So the copy is made by Finalize, before teardown, and the notice points at the copy instead of at the worktree.
- Study runs that set `darn.report_dir` already have a prompt passage telling the writer to commit the report as a file.
  This change leaves that passage as it is and covers the case where a run still ends with an empty diff.

## Tests

- `TestFinalize_RecordsWhetherTheLandedDiffIsEmpty` now also asserts that an empty landing leaves the description's exact bytes in the kept directory, and that a landing that changed a path, a failed path read or an unknown base leaves none there.
- `TestLandNotices` gains `AnEmptyLandingTellsTheOrchWithTheNoticeOff` and `AnEmptyLandingNeverReadAheadOfLandTellsTheOrch`.
  Each pins that the line, including the kept path, goes out once with the setting off or never read.
  On the merge base, both rows and the Finalize assertion fail.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
