---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (`internal/weaverengine/record.go`, `run.go`, `run_test.go`): `endAttempt` sets the batch record's status to waiting on a needs-parent verdict; `runBatch` clears a waiting status before it appends the next attempt.
  The existing `NeedsParentStopsAtOnceWithItsNeed` subtest asserts the record's status.
  Red-checked: with the `record.go` line removed, `TestRun/NeedsParentStopsAtOnceWithItsNeed` failed with `batch status = ""; want "waiting"`; restored, the weaverengine and beamcli packages pass.
- F2 (`docs/overview.md`): the pane paragraph gains the batch-lines sentence.
  The affected-set fork found the `lym beam status` summary line at the dobby section also omitted them; it is fixed in a second commit, since the first had landed.
- F3 (`internal/beamcli/cli.go`): the `status` help's `Long` text names the batch lines.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: LOW, `docs/overview.md` summary line omitted the batch lines; fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
