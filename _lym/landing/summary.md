# Record and report the local run of farm-skipped tests apart

A passing farm run whose tests skipped for a program or host capability the farm lacks
runs those tests again on the hub's machine, and folds their counts into the farm attempt's run record.
`lym gate report` therefore showed a call's tests with that local run mixed in,
and the extra tests and test binaries it cost could only be estimated from a call's logs.

## What changes

- `gateslot.RunRecord` gains `skipped_rerun`, a `SkippedRerun` holding:
  - `tests`, the tests, subtests included, that passed or failed in the local run;
  - `binaries`, the test binaries it started, one per package whose binary ran.

  It is set in `runSkippedHere` once the moved tests ran, whether they passed or failed.
  It stays absent when no test moved, or when the moved tests could not run on this machine.
  The record's own test counts still include the moved tests, as before.
- `lym gate report` adds `skipped_rerun_tests` and `skipped_rerun_binaries` to each row of `calls`.
  They sum the records that count toward the call's other figures,
  so a first attempt that a tier's rerun replaces adds nothing to them either.
- The package docs of `gatecli` (report and farm passages), the report's help text and `docs/gate-farm.md` name the new fields.

## Design decisions

- The new figures sit beside the folded counts rather than replacing them.
  A call's `passed`, `skipped` and other counts keep their meaning: what the call judged, wherever each test ran.
- The figures go on the call rows, not the per-slug rows, since a cost section cites a call by id.
- `binaries` counts the packages whose test binary ran, the same set as the record's `launches`.
  Only the `go-json` counter can select tests by name, so every such local run has that list.

## Tests

- `TestGateReport` gives `skipped_rerun` to a record of one call and to every record of the call whose tier was rerun.
  It checks that the replaced first attempt adds nothing and that the rerun and its guard step add theirs.
- `TestFallbacksOverAScriptedFarm`'s rows for moved tests check the last record's `skipped_rerun`:
  one test and one binary when the moved test passes or fails here,
  no test and one binary when it skips here too, and none when it gets no local slots.

## Merge danger

**Door:** two-way
**Blast radius:** gate
