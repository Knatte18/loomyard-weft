---
round: 1
focus:
  - "internal/loomcli/runshub_helper_test.go: does the once-per-binary template keyed by slug list and start state share no mutable state between copies, including under t.Parallel, and does a failed template build fail every test that copies it?"
  - "internal/loomcli/finalize_queue_integration_test.go, the merged leave-out batch: does each member's cause still make that member the one left out, or can one cause's setup mask another's, so a member would be left out for the wrong reason?"
  - "Deleted subtests in finalize_queue_integration_test.go (including the APlainLandingNamesItsCommitAndCarriesTheRowInItsRecordsCommit, EachRunRecordsItsOwnLandingCommit and ABatchOfTwoRunsNamesEachRunsOwnChainCommit cases): does any deleted test guard data loss or corrupted run state that no remaining test asserts, beyond the two behaviours the change description lists?"
  - "internal/loomcli/landlocally_integration_test.go, parentpush_integration_test.go and projectrecord_integration_test.go: does the order-dependent beam hub test (one copy, shortname removed last) let an earlier step's leftover state change a later step's outcome?"
  - "Change description against the diff: the claim that no production code changes, the test counts before and after, and whether the 'Behaviours no longer reached' list covers every deleted assertion; check the Merge danger call against the diff."
---

The diff is tests only, so the focus is on whether the merged tests still check what the removed ones did and on fixture isolation.
