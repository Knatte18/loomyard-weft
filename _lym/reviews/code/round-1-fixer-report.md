---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1 (`07dd22100`, wording in `ce36755ca`): `Runner.RecordInterruptedStop` returns nil only for `ErrNoRunRecord` and returns every other `FindRun` error wrapped.
  Its doc states what is returned.
  The completion-signal audit set gains `RecordInterruptedStop [Errorf]` with its justification.
  No test was added.
- F2 (`32b187282`, comment in `74af85514`): `TestWiredRenewal_MovesARunRecordedOnTheDefaultAccount` asserts that `wireCLI` sets `recordStop`.
  Red-checked in tier 1: with the wiring line removed from `cli.go`, it failed with "wireCLI left recordStop nil".
  The stronger assertion the review marked unverified was not made.
- F3 (`479344a44`): the sweep block is removed, and the test is renamed to `TestRecordInterruptedStop_RecordsTheStopAndLeavesTheStrand` with a reworded comment.
  The unverified fact holds: with the sweep's `runOutcomeStopped` keep removed, `TestSweepOrphans_AgeGuardAndLiveGuid` failed with "interrupted run dir was removed, want kept".
  The renamed test was red-checked in the same tier 0 run: with `rs.Interrupted = interrupted` removed, it failed with "interrupted false".
- The change description's `Tests` and `Design decisions` sections follow the changes, and `lym loom validate-description` passes.

Final runs: tier 0 on `internal/shuttleengine` and `internal/orchcli`, and tier 1 on `internal/orchcli`, all with no failures.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM (change description names the old test and its dropped sweep assertion): fixed.
- fix-proposal, LOW (the `RecordInterruptedStop` comment does not say that an absent `run.json` also yields an error): fixed.
- fix-proposal, LOW (the renewal test's comment does not mention the wiring it now pins): fixed.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
