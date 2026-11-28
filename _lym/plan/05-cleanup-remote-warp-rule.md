# Card 5 — cleanup-remote-warp-rule

**Create:**
- `plan:internal/fabriccore#FieldRemoteWarp` -> `const FieldRemoteWarp Field = "remote_warp"`
- `plan:internal/fabriccore#RemoteWarpFacts` -> `type RemoteWarpFacts struct`
- `plan:internal/fabriccore#RemoteWarpEntries` -> `func RemoteWarpEntries(facts RemoteWarpFacts) []fabriclayout.RemoteWarpBranchEntry`
- `plan:internal/fabriccore#RemoteWarpDelete` -> `func RemoteWarpDelete(snapshot Snapshot) Answer`
- `plan:internal/fabriccore_test#TestRemoteWarpSweep` -> `func TestRemoteWarpSweep(t *testing.T)`
- `plan:internal/fabricengine#RemoteWarpSnapshotForTest` -> `func RemoteWarpSnapshotForTest(t *Topology, l *lymcwd.Location, apply bool, openPRHeads map[string]bool) (fabriccore.Snapshot, fabriclayout.RemoteWarpCleanupResult, error)`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabricengine#Topology.cleanupRemoteWarp`
- `internal/fabricengine#Topology.deleteLeftoverUnderLock`
- `internal/fabricengine#unlandedReason`
- `internal/fabricengine_test#TestCleanupRemoteWarp_ApplyDeletesOnlyTheCandidate`

**Delete:**
- `internal/fabricengine#Topology.keptReason`
- `internal/fabricengine#hasWeftEvidence`
- `internal/fabricengine_test#TestCleanupRemoteWarp_DryRunClassifiesEveryBranch`
- `internal/fabricengine_test#TestCleanupRemoteWarp_NilOpenPRHeadsRefusesEveryDeletion`
- `internal/fabricengine_test#TestCleanupRemoteWarp_BranchPrefixSetOverBareBranches`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#remoteBranchTips`
- `internal/fabricengine#remoteTagRefs`
- `internal/fabricengine#remoteDefaultBranch`
- `internal/fabricengine#checkedOutBranches`
- `internal/fabricengine#checkUnlandedRemoteTip`
- `internal/fabricengine#Topology.lockPairTeardown`
- `internal/fabricengine#CleanupRemoteWarpWithHookForTest`
- `internal/fabricengine_test#TestCleanupRemoteWarp_FailedTagPushKeepsTheCandidate`
- `internal/fabricengine_test#TestCleanupRemoteWarp_BranchPrefixSetTakesTheBareSlugsLock`
- `internal/fabricengine_test#TestCleanupRemoteWarp_MovedTipKeepsTheBranchWithAnError`
- `internal/fabricengine/doc.go`

**Intent:** Move the rules of `CleanupRemoteWarp` into `internal/fabriccore`'s new `remotewarp.go`.

`RemoteWarpFacts` holds whether the code store has an origin remote, origin's code branch tips, origin's default branch, origin's records branches and archive tag refs, the checked-out branches, the open pull request heads with whether they are known (nil today), each branch's slug and pair branch names under the configured prefix, and each branch's landed verdict read through `checkUnlandedRemoteTip`, read only for a branch that passes the earlier conditions, as `unlandedReason` reads today.
`RemoteWarpEntries` gives each branch today's kept reason in today's order (default branch, empty slug, no weft evidence with the prefix rule on archive tags, checked out, pull requests unknown, open pull request head, unlanded) or marks it a candidate.
`RemoteWarpDelete` is the per-candidate rule under the slug's teardown lock, which the engine takes by one try through `lockPairTeardown` before it asks the rule; the lock's answer is a fact of the candidate, held, busy or the lock error's text.
Busy keeps it with `teardownLockHeldReason`, another lock error fills `Error`; a reread that finds the branch checked out keeps it; then `OwedTagPushes` over the code store alone, a failed push filling `Error`: the engine fills `Snapshot.Teardown` with a discard-kind job of the slug and no task tip, so `OwedTagPushes` reads the code store's tags with none left out, as today's `pushLocalArchiveTags(rec, repoDir, slug, "", …)`; then the landed verdict reread with local branches left out, a failure keeping the branch with "kept: with local branches left out, …"; then an `ActionRefDelete` on origin leased on the enumerated tip, through `destroy.go`'s `deleteRemoteBranch` with `ownedPairWarpBranch` and `dirtyUnlandedRemoteTip` as today.
A refusal or a lost lease fills `Error` with today's text.
No apply, or unknown pull requests, deletes nothing.
A code store with no origin returns today's `SkippedReason`.

**Tests.** `internal/fabriccore`'s new `remotewarp_test.go` is tier0, about 0.1 seconds added to one tier0 run.
`TestRemoteWarpSweep` holds every kept reason, the prefix rule, unknown pull requests, the busy lock, another lock error, the checked-out reread, a failed owed push and the action order.
`TestCleanupRemoteWarp_ApplyDeletesOnlyTheCandidate`'s `DeletesOnlyTheCandidate` row becomes the sweep's seam test (D6): through `RemoteWarpSnapshotForTest` it asserts what the sweep read on a real hub, and it asserts the end state and the exact `Mutations` entries (D4, D5); its interleaving rows stay.
Kept as they stand: `TestCleanupRemoteWarp_FailedTagPushKeepsTheCandidate`, `TestCleanupRemoteWarp_BranchPrefixSetTakesTheBareSlugsLock`, `TestCleanupRemoteWarp_MovedTipKeepsTheBranchWithAnError` (interleaving and the lease over git).
Deleted, held by `TestRemoteWarpSweep`: `TestCleanupRemoteWarp_DryRunClassifiesEveryBranch`, `TestCleanupRemoteWarp_NilOpenPRHeadsRefusesEveryDeletion`, `TestCleanupRemoteWarp_BranchPrefixSetOverBareBranches`.

**ImpactSummary:** `CleanupRemoteWarp` keeps its signature and result; only `cleanupremotewarp.go` and its tests change, and `fabriccli`'s sweep caller is unaffected.
