# Card 4 — realign-reflog-expiry

**Create:**
- `plan:internal/fabricengine#expireRealignedReflogs` -> `func expireRealignedReflogs(repo *gitrepo.Repo, boltDir string)`

**Edit:**
- `internal/fabricengine#realignBolt`
- `internal/fabricengine/doc.go`
- `internal/fabricengine/housekeeping.go`
- `internal/fabricengine_test#TestReconcile_RepairsALocalHubAndSettlesItAgainstOrigin`

**Uses:**
- `plan:internal/gitrepo#Repo.ExpireUnreachableReflog`
- `internal/fabricengine#originNamespaceAt`
- `internal/fabricengine_test#syncGit`
- `internal/fabricengine_test#headBranch`

**After:**
- `3-history-rewrite-writes`

**Intent:** Carry out D7 and D6's last step: once a Bolt has realigned onto a squashed board branch, expire the reflog entries that name the old history.

`expireRealignedReflogs` lives in `internal/fabricengine/housekeeping.go`, which owns store gc, repack and archive-tag expiry under PATTERN-fabric-boundary.
The file's header comment gains the reflog expiry after a realign, and its closing sentence that gc deletes only unreachable objects older than a day and expired reflog entries names that this expiry drops at once the entries no tip reaches.
It reads the board checkout's branch through `Repo.HeadRef` and the store's namespace through `originNamespaceAt`.
The checkout is never detached there: `realignBolt` runs only with a base from `judgeBoltRealign`, which reads nothing on a detached HEAD.
It then calls `Repo.ExpireUnreachableReflog` on:
- `refs/heads/<branch>`;
- the branch's tracking ref, `refs/remotes/origin/<branch>`, the ref `judgeBoltRealign` reads in both layouts;
- `HEAD`, run in the Bolt directory, so it names the Bolt worktree's own HEAD;
- in the two-repository layout, where the namespace is the identity one, `refs/remotes/origin/HEAD`, which today has an empty log and stays as a guard.
A ref the store does not hold, read through `Repo.RefObject`, is skipped.
It runs no prune and no gc: housekeeping's existing compaction prunes the objects later, with its one-day prune expiry.
Like the rest of housekeeping it is best-effort: each failure is logged at Warn and never fails the realign.

`realignBolt` in `internal/fabricengine/boltrealign.go` calls it after `runReplay` returns no error, through `newSnapshotReader("", nil).repo(boltDir)`.
`realignBolt` is the one mover the Bolt pull, the origin reconcile and the rejected-push retry share, so every realign expires, and only a realign does: a conflict returns `ErrReplayConflict` and expires nothing.
Bound: the expiry drops only entries their ref's tip no longer reaches, so the entry naming each tip stays for the next squash's realign read, and a commit set aside under a `set-aside/` tag stays reachable through the tag.

`fabricengine/doc.go`'s sentence that housekeeping.go runs gc and repack and deletes local archive tags gains the reflog expiry after a realign.

Test: extend the subtest `RealignsTheBoardOntoASquashedOriginAndReplaysItsOwnCommit` of `TestReconcile_RepairsALocalHubAndSettlesItAgainstOrigin` (tier1).
After the reconcile, `git rev-list --all --reflog` in the board lists neither the pushed tip `tip` nor the replaced `localOnly`,
and `git reflog show refs/heads/<branch>` still lists the board's HEAD.
Without the expiry the branch's and HEAD's reflogs reach both, so the assertion fails.

**ImpactSummary:** One new best-effort step at the end of the single realign mover; its three callers and their results are unchanged.

**Commit:** 4: Expire a realigned Bolt's reflog entries for the old board history
