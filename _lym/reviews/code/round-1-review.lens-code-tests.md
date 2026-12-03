```yaml
lens: code-tests
outcome: reported
```

**Per critical behaviour, the test that pins it**

- Plain single landing writes its index row and kept tip (tracked run record) — `TestFinalizeQueue_LandsOneRunAlone` (finalize_queue_integration_test.go:735-739), moved from the deleted `APlainLandingNamesItsCommitAndCarriesTheRowInItsRecordsCommit`.
- Batch leader records and lands its own chain commit — `TestFinalizeQueue_LandsABatch/ThreeRunsLandWithOneGateRunOverTheDetachedChainCommitAndEachRecordsItsOwn` (:1185-1188).
- A middle batch member records and lands its own chain commit, size measured from the leader's — same subtest (:1190-1203).
- Index rows of leader and middle member name their own chain commits — same subtest (:1204-1205).
- Index row of the batch's LAST member (the chain-tip commit) — **none**. Deleted `ABatchOfTwoRunsNamesEachRunsOwnChainCommit` asserted it (`requireRow("two", wantRow("two", rev("HEAD")))` at base); no remaining test in internal/loomcli or internal/landingshed asserts it.
- A member that cannot land is left out (no outcome, no landing, work not on the parent) — `TestFinalizeQueue_LeavesOutAMember/ABatchLeavesOutEveryMemberThatCannotLandAndLandsTheRest` (:1768-1776), every cause in one batch.
- A member behind origin keeps its task branch (no lost work) — same subtest (:1777-1779).
- Conflicting member gets the conflict outcome; one whose work the chain holds gets none; neither lands — `LandsABatch/AMemberConflictingWithTheChainGetsTheConflictOutcomeAndOneWhoseWorkItHoldsGetsNone` (:1395-1402).
- Project record commit stages the project dir, not the discussion dir — `TestBeamHub_DecisionSeamsAndTheProjectRecordCommit` via `requireProjectRecordCommitted`.

**Findings**

1. MEDIUM · design · `internal/loomcli/finalize_queue_integration_test.go:1204-1205` — No test now asserts the index row of a batch's last member, whose commit is the chain's tip. That row is a tracked run record, and a wrong landing commit there corrupts it. The deleted subtest asserted `requireRow("two", wantRow("two", rev("HEAD")))` at base. The merged three-run subtest asserts only "one" (HEAD~2) and "two" (HEAD~1), and never runs or checks "three"'s deps. A grep of internal/landingshed/*_test.go finds no row assertion for a batch member at the chain tip. The decision record says "Keep any test that guards against data loss or corrupted state". Fix: in the merged subtest, also run "three"'s member Finalize and assert `requireRow("three", wantRow("three", rev("HEAD")))`.

2. NIT · design · finalize_queue_integration_test.go:1682-1817 — The merged leave-out test asserts only an empty outcome and the work off the parent for each member. It no longer shows which cause left each member out. The change description already lists this loss, and it is not a data-loss guard, so it stays a NIT.

No narrow tests that one broad test could hold were added by the diff (`requireProjectRecordCommitted` is a helper inside the one broad test, not a test).

Tool calls:
1. Grep of `*_test.go` across internal/ for IndexRow/LandingCommit row assertions — to learn whether any test outside loomcli asserts a batch tip member's row, which my context did not show.

No throwaway repositories created.
