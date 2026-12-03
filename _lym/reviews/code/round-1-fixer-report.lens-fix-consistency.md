LOW — `_lym/landing/summary.md`, "Tests" section.
The section lists only the `finalize_batch_test.go` tier0 tables.
The fix added the loomcli subtest `TestFinalizeQueue_LeavesOutAMember/OneMemberLeftOutAtLandingLeavesTheOthersLanded`, which the section does not mention.
The line the fix wrote at summary.md:31 refers to the take-stage subtest, not the new one.
Evidence: summary.md:31 and the "Design decisions" bullet "The loomcli landing-queue integration test stays the one flow test of a batch."

Everything else agrees; no twin left unchanged.
Tool calls: none.
Throwaway repositories: none.
