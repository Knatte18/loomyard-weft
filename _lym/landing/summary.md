# Report the local rerun of farm-skipped tests apart from the farm record

`lym gate report` folded the counts of the local rerun into the farm call's record.
The rerun covers the tests a farm call skipped for a capability the farm host lacks.
Its added cost, in tests and test binaries, could not be read from the report.

The run record now holds that cost in a `skipped_rerun` field, with the tests and the test binaries the rerun started.
`lym gate report` sums it per call in `skipped_rerun_tests` and `skipped_rerun_binaries`.
The record's ordinary test counts still include the moved tests, so existing totals do not change.

## Design

- `counter` gains `Started() (tests, binaries int)`.
  The `go-json` counter counts a test binary per package that started one, including a binary that never closed its package.
  It counts a test per `run` event in those packages.
  A package the test cache answered, one with no test files and one whose build failed add to neither figure.
  The VSTest and JUnit counters return zeros.
- `runSkippedHere` sets `SkippedRerun` on the tier's record once the rerun's output joins the result.
  A run that moved no test, or whose moved tests could not run here, leaves it nil, and `omitempty` keeps the field out of the record.
- The report adds `skipped_rerun_*` for a call from each record it counts toward the call.
  A tier's rerun replaces its first attempt in the call, so the replaced attempt's `skipped_rerun` is not added.
- `gateslot.RunRecord` gains the optional `skipped_rerun` field, so the persisted run record's JSON shape changes.
  Older readers ignore it.
- `docs/gate-farm.md`, the `gatecli` package doc and the report help describe the fields.

## Check by hand

- `SkippedRerun` is set after `runSkippedHere` in `internal/gatecli/farmroute.go` returns early for a rerun that never ran.
  A rerun whose test binary was killed, or whose moved tests skip again here, still gets it, counting the tests that sent a `run` event.
  Check that this is the cost wanted for those two cases.
- No farm call was run against the new fields.
  The unit tests cover the counter and the report, and the fallback integration cases check the record's `SkippedRerun`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
