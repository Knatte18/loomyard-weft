# Always report an empty landing and name where its change description is

A run whose landing changed no file of its parent branch ended done in silence.
Finalize recorded the landing as empty, but dobby sent its landing line only when `beam.land_notice` read on.
The run's change description was never lost: the writer row commits `_lym/landing/summary.md` into the run's records, and the archive tag carries it.
But nothing told the parent session that none of the run's work had landed, or where the description of a study run that committed no file lives.

Closes #406

## What changes

- **Dobby always reports an empty landing.**
  `rememberRuns` now owes an empty landing's line whatever `beam.land_notice` reads, the same way it already does for a landed motif run's Sketch line.
  The line is classed as a hand-back, so it always wakes the parent session and is never batched.
- **The line names the committed description.**
  It names the description's path in the run's records, `RunView.ChangeDescription`, which `battencli` fills from the landing directory when the landed-commit file marks the landing empty.
  It also names `lym report landed --slug <slug> --extract <dir>`, which restores the description once the run is archived.
- `contracts/orchrole/orch-role.md`'s After landing section says what the empty landing's line means and asks the reader to file what the description reports, such as a study's findings.
- The package docs of `dobbyengine`, the hand-back and landing class docs, `docs/overview.md` and the `beam.land_notice` template comment and key docs now describe the new behaviour.

## Design decisions

- The fix reports the empty landing but does not halt the run at Describe or PR-Review.
  A run can land empty for a legitimate reason, such as work that the parent already holds.
  Halting every such run would turn a case Finalize already handles into a stop that the parent has to resolve by hand.
- Dobby only learns of the landing once the run is past its Land row, which can be after teardown.
  The notice therefore points at the run's records and the verb that reads them, never at the worktree.
- An existing prompt passage tells a writer to commit its report as a file, but only on a run that sets `darn.report_dir`.
  The docs profile sets none (`internal/runprofile/template.yaml`), so the passage never reaches a docs-profile run like the reported one.
  This change only makes such a run's empty landing reported, with its description findable.
  Making a bench or study run's report land as a file is left to a follow-up.

## Tests

- `TestLandNotices` gains `AnEmptyLandingTellsTheOrchWithTheNoticeOff` and `AnEmptyLandingNeverReadAheadOfLandTellsTheOrch`.
  Each pins that the line, with the description's path and the restoring verb, goes out once with the setting off or never read.

## To check by hand

- A bench or study run on the docs profile still does not land its report as a file (`internal/runprofile/template.yaml`, the docs profile's darn row sets no `report_dir`).
  Confirm that reporting the empty landing and naming the committed description is enough for this change, with the file landing left to the follow-up.
- No end-to-end run of an empty landing was made.
  Confirm on a live empty landing that the line arrives with the notice off and that `lym report landed --slug <slug> --extract <dir>` restores `_lym/landing/summary.md` from the archived run.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
