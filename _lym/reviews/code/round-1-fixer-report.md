---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F1** (`internal/loomcli/runshub_helper_test.go`): the mutex-guarded lazy map is gone.
  `runsHubStartStates` lists every start state, and the package-level `runsHubRegistrations` is built from it at initialisation.
  `runsHubRegistration` takes the `testing.TB`, only looks the key up, and fails naming `runsHubStartStates` when a state is missing.
  The list holds every `newRunsFixture` and `newQueueHub` start state found by grep, including the leave-out batch's 13 slugs, which come from the new `leftOutMemberSlugs`.
  The leave-out test clones `leftOutMemberSlugs` instead of declaring its own list.
- **F2** (`internal/loomcli/finalize_queue_integration_test.go`): the three-run batch subtest reads `third` beside `first` and `second`, lands the tip member `three` in its own call, and asserts its recorded and landed lists equal `[third]` and its index row is `wantRow("three", third)`.
  Red-check: with `internal/landingshed/landingrecord.go` forced to write `LandingCommit = "broken"` for slug `three`, `TestFinalizeQueue_LandsABatch/ThreeRunsLandWithOneGateRunOverTheDetachedChainCommitAndEachRecordsItsOwn` failed at the `three` index row; after the restore, `git diff` held only the comment edit and the test passed.
  The subtest's comment and the description's "Merged batch flows" bullet now name the tip member too.
- **F4** (`_lym/landing/summary.md`): the opening says every scenario is still checked except the one listed under Behaviours no longer reached.
  The tip-member bullet is removed from that section.
  `lym loom validate-description` passes.

- **Gate findings:** the subtest comment above reached 120 characters.
  It is now two lines, one sentence each, in `internal/loomcli/finalize_queue_integration_test.go`.

The gate run of `./internal/loomcli` in tier 1 over `TestFinalizeQueue_LandsABatch`, `TestFinalizeQueue_LeavesOutAMember` and `TestWriteLedgerLanding` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the description's "Merged batch flows" bullet describes only the leader and a member. Fixed.
- fix-consistency, LOW: the subtest's comment says "a member in its own". Fixed.
- fix-proposal, LOW: the same "Merged batch flows" bullet, a duplicate of the fix-consistency finding. Fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None. F3 is a `decision`-class finding held by the parent and is left out of this report.

## Rulings

None reached this round.
