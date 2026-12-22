# Revert the landing, fabric and git test cut

`revert-landing-fabric-cut` · Task · enhancement, testkit, landing, fabric, git · running · Code-Burler-Review

## Goal

Take the landing of `test-cut-landing-fabric`, commit `77ef2fb2f` "Move landing and fabric decisions into table-tested pure functions", back out of `main`.

Operator decision (2026-12-22): the task was to cut tests, but it added about 6,100 net production lines and 3,600 net test lines.
It is reverted whole, and the work is redone from the code as it was before.

## Method

- Run `git revert -m 1 --no-commit 77ef2fb2f` when it is a merge commit, else the same without `-m 1`, and commit the result.
- Revert every file of that commit, its docs, guard tests, allowlist entries and file length caps included. Keep nothing of it.
- Change nothing else: no clean-up, no rewording, no new test.

## Conflicts with later landings

`tent-out-1-exits` may land before this task and touches some of the same files.
Where a file it deleted conflicts with the revert, keep the file deleted.
Where both changed a file, take the text from before `77ef2fb2f` and apply that task's own change to it.
The code that task removed must stay removed.

## Done when

- `internal/landingcore` is gone, and nothing names it.
- Against `77ef2fb2f`'s first parent, the files that commit changed differ only by what other landed tasks changed.
- Every gate passes. Where a test cost baseline from that commit stands in the way, change the baseline with its reason, never a test.
