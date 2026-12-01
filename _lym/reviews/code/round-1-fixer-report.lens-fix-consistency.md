Task: check the fix-consistency lens over the change set, meaning add.go's restored doc lines, the summary's figures and the merge-siblings test edits.

Findings: LOW only.

**LOW — `_lym/landing/summary.md`, "Design decisions" bullet "Two test assertions go with the fields they read"**
- The fix to F3 removed a third test change: the `PushWeftUnaffected` subtest of `TestMergeSiblings_Dispositions`.
- The bullet still says "Two test assertions" and names only the `TestIntegrateWeft` and `TestTeardownResult` ones, so it is now stale.
- Evidence: the commit `2912cf3df` removes the subtest because `PushWeft` is test-only, and the bullet at summary.md lines 50–51 was not updated.
- The change description says "The rest of each test is unchanged", which still holds. The count and the list of removed assertions no longer cover the whole change.

Checked, no finding:
- The summary's new figures agree with the repository. Test lines for `internal/fabricengine` count 48 310 at base and 48 330 at HEAD, matching the summary's 48 330. The `numstat` of `add.go` (+13) matches the 34 983 → 34 996 production change.
- The Sum cells (53 940 and 65 796) follow from the per-package cells.
- No other file cites `PushWeftUnaffected` or "PushWeft and the read-only verbs". The grep found none outside the review.
- The restored `Add` doc lines match the base commit's wording, and the `ErrNotLive`, `ErrAdoptLocalCheckedOut` and `ErrRecordsWorktreeNotPair` references stay in the comment. I did not check that those types still exist.

Tool calls:
1. One Bash call ran grep for stale `PushWeft` and `PushWeftUnaffected` references and counted test lines at base and HEAD. My context did not hold either the repo-wide references or the per-commit counts.
