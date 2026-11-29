```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, looking for members of each finding's set (lock holders, retries, tests, docs) that the fix missed.

List of findings or parts left unchecked (6-call cap used):
- F1 (partial): I did not follow the callees of the weft-write-lock holders in `anchorchange.go`, `anchormarker.go`, `addanchor.go`, `remove.go` and `commit.go`. A grep of those files showed no fetch or push call in them beyond detached spawns.
- F1 (partial): I did not read the write closures that run under the board write lock through `CommitWritten` and `PullThenCommitWritten` (`configcli`, `boardengine`, `hubreconcile`, `fabriccli`) for network calls.
- F3, F4: not set-shaped, so not rerun.
- F5, F6, F7, F8: checked.

no findings

What the searches covered:
- The weft and board lock holders I did read show no fetch or push under the lock: `commitDirty`, heddle's render and save, `CommitEmptyWithTrailers`, and the records locks pairteardown's cancel holds around ending processes.
- Both retries (`retryBoltPush`, `retryWeftPush`) have a lock-free-during-push test.
- No Go or Markdown text I searched still says the merge fetches under the lock.

Tool calls:
1. Grepped the weft-lock holder files for network and lock calls; my context had only the list of lock sites.
2. Grepped board-lock holders and held-lock deferral docs; my context had neither.
3. Read board `commitDirty`, heddle's two lock sites and two spans of `recordsgit.go`; none were in context.
4. Grepped `HoldRecordsWriteLock` callers and stale merge-fetch wording; not in context.
5. Read pairteardown's records-lock hold and the `ownerset.go` pull closure; not in context.
6. Read `endOwnedUnderWriteLocks` in `cancel.go` to see what runs under the lock; not in context.
