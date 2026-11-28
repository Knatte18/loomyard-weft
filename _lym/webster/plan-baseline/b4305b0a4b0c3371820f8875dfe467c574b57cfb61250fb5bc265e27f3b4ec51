# Card 4 — cleanup-rule

**Create:**
- `plan:internal/fabriccore#FieldCleanup` -> `const FieldCleanup Field = "cleanup"`
- `plan:internal/fabriccore#CleanupFacts` -> `type CleanupFacts struct`
- `plan:internal/fabriccore#PrimaryWeftFacts` -> `type PrimaryWeftFacts struct`
- `plan:internal/fabriccore#PrimaryWeftBranch` -> `func PrimaryWeftBranch(facts PrimaryWeftFacts) (string, *Refusal)`
- `plan:internal/fabriccore#CleanupEntries` -> `func CleanupEntries(facts CleanupFacts) []fabriclayout.CleanupBranchEntry`
- `plan:internal/fabriccore#CleanupOrphan` -> `func CleanupOrphan(snapshot Snapshot) Answer`
- `plan:internal/fabriccore_test#TestPrimaryWeftBranch` -> `func TestPrimaryWeftBranch(t *testing.T)`
- `plan:internal/fabriccore_test#TestCleanupSweep` -> `func TestCleanupSweep(t *testing.T)`
- `plan:internal/fabricengine#CleanupSnapshotForTest` -> `func CleanupSnapshotForTest(t *Topology, l *lymcwd.Location, apply, remote bool) (fabriccore.Snapshot, CleanupResult, error)`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabricengine#Topology.Cleanup`
- `internal/fabricengine#Topology.cleanupOrphan`
- `internal/fabricengine#primaryWeftBranch`
- `internal/fabricengine#deleteWeftBranch`
- `internal/fabricengine_test#TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable`
- `internal/fabricengine_test#TestCleanup_ApplyArchivesEachOrphanBeforeDeleting`

**Delete:**
- `internal/fabricengine_test#TestCleanup_PrimaryBranchSurvivesForceWhenNotCheckedOut`
- `internal/fabricengine_test#TestCleanup_VerdictIsIndependentOfDryRunAndForce`
- `internal/fabricengine_test#TestCleanup_DryRunWithRemoteDeletesNeither`
- `internal/fabricengine_test#TestCleanup_RemoteFalseLeavesRemoteCopyIntact`
- `internal/fabricengine_test#TestCleanup_ProtectedEntryUntouchedOnRemote`
- `internal/fabricengine_test#TestCleanup_NoOriginDeletesAndReportsArchiveSkip`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#liveWarpBranchSet`
- `internal/fabricengine#listWeftBranches`
- `internal/fabricengine#tagWeftTipForArchive`
- `internal/fabricengine#Topology.holdTeardown`
- `internal/fabricengine#teardownLockHeldReason`
- `internal/fabricengine#resolvePairWeftBranch`
- `internal/fabricengine#originRemoteName`
- `internal/fabricengine#resolveManagedBranch`
- `internal/fabricengine#SetCleanupAfterEnumerateForTest`
- `internal/fabricengine_test#TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout`
- `internal/fabricengine_test#TestCleanup_NoOriginUnderApplyAndRemoteSkipsOnceReportsOnce`
- `internal/fabricengine_test#TestCleanup_RemoteFailureIsNonFatal`
- `internal/fabricengine_test#TestCleanup_DetachedWarpHeadProtectsCheckedOutWeftBranch`
- `internal/fabricengine_test#TestCleanup_ArchiveFailureKeepsTheLocalTagAndContinuesSweep`
- `internal/fabricengine/doc.go`

**Intent:** Move the rules of `Cleanup` into `internal/fabriccore`'s new `cleanup.go`.

`PrimaryWeftFacts` holds what `primaryWeftBranch` reads today: whether the records store reads the one-repository namespace, the value of `lym.primeRecordsBranch`, whether the records store holds that branch, the board checkout's branch, and the read failures by step.
`PrimaryWeftBranch` returns the primary records branch, or a refusal whose text is today's, the way forward naming the `git config` command included; a reader failure keeps today's "cannot read …; refusing to enumerate" text.
`primaryWeftBranch` stays the engine's wrapper with its signature and error texts, reading `PrimaryWeftFacts` and calling `PrimaryWeftBranch`, so `destroy.go`'s `resolvePairWeftBranch` and `resolveManagedBranch` keep their refusals unchanged and `destroy.go` gains no rule.
`CleanupFacts` holds the remote flag and the remote pre-check (records root and origin URL, read only when remote is set), the live warp branches, the listed records branches with their checked-out worktree, the primary branch, the apply flag and the branch prefix.
Per candidate it also holds the lock's answer, the rereads and the results the runners kept: the archive tags, the remote fields and the in-process remote half's error.
It also carries the origin remote's name, which the engine fills from `originRemoteName`, so the remote pre-check's skip reason spells it with no literal in the core.
`CleanupEntries` classes each listed branch as today: not a records name → protected; live pair → no entry; primary → protected; checked out → protected; dry run → listed; otherwise a candidate.
`CleanupOrphan` is the per-candidate rule under the slug's teardown lock, which the engine takes by one try through `holdTeardown` before it asks the rule, as today; the lock's answer is a fact of the orphan, held, busy or the lock error's text.
The rule lists actions only; `CleanupEntries` builds each candidate's entry (`Skipped`, `SkippedReason`, `Error`, `ArchiveTag`, `OriginArchiveTag` and the remote fields) from those facts.
A busy lock is a busy verdict: the rule lists nothing, and the engine fills the skip reason from `teardownLockHeldReason`, which stays in `cleanup.go` with `cleanupSweepRerun`, so the core repeats no engine text; another lock error fills `Error`, and the rule lists nothing; a failed reread of the live branches fills `Error` with today's text; a reread that finds the pair live leaves no entry; then an `ActionTag` of the archive tag at the local tip (none with no origin, the skip reason recorded once per verb), an `ActionRefDelete` of the local records branch through `deleteWeftBranch`'s gate, and, unless the archive was skipped, an `ActionSeamCall` of `SeamTeardownChild` handing the job with `DeleteWeftOnOrigin` set when the branch was deleted and the remote pre-check passed.
A failed tag fills `Error` and keeps the branch.
A remote half that ran in process and failed fills `Error` with today's "archive weft branch … failed" text.
The engine reads the facts through today's reads and runs the actions; `RemoteSkippedReason` and `ArchiveSkippedReason` are set once per verb, as today.

**Tests.** `internal/fabriccore`'s new `cleanup_test.go` is tier0, about 0.1 seconds added to one tier0 run.
- `TestPrimaryWeftBranch` takes the rows of `TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable` that judge a value (key unset, names no branch, names the board branch) and the two-repository answer.
- `TestCleanupSweep` holds the classification, dry run and force independence, remote off, a protected entry under remote, the busy lock, another lock error, a failed and a live reread, a failed remote half, the archive skip reason once per verb with remote off and with remote on, a runner-kept refusal reason of the remote half copied into the entry byte for byte, and the job's verdict.

`TestCleanup_ApplyArchivesEachOrphanBeforeDeleting`, tier1, becomes the sweep's seam test (D6): through `CleanupSnapshotForTest` it asserts the phases and facts read on a real hub, and it asserts the end state and the exact `Mutations` entries (D4, D5).
It keeps its `OriginMovedBeforeTheDeleteKeepsItsBranch` row, which card 2 names as a holder of the lease git rejects after origin moved.
`TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable` keeps `TwoRepositoryBoardGone` and `OneRepositoryConfigUnparsable`, the reads that fail over real git.
Kept as they stand: `TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout` (the board branch read after a real checkout), `TestCleanup_NoOriginUnderApplyAndRemoteSkipsOnceReportsOnce` (the remote pre-check), `TestCleanup_RemoteFailureIsNonFatal` (a refused origin delete), `TestCleanup_DetachedWarpHeadProtectsCheckedOutWeftBranch` (the checked-out read), `TestCleanup_ArchiveFailureKeepsTheLocalTagAndContinuesSweep` (a remote archive failing over git after the local delete).
Deleted, with what holds each: `TestCleanup_PrimaryBranchSurvivesForceWhenNotCheckedOut` by `TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout`; `TestCleanup_VerdictIsIndependentOfDryRunAndForce`, `TestCleanup_DryRunWithRemoteDeletesNeither`, `TestCleanup_RemoteFalseLeavesRemoteCopyIntact` and `TestCleanup_ProtectedEntryUntouchedOnRemote` by `TestCleanupSweep`; `TestCleanup_NoOriginDeletesAndReportsArchiveSkip` by `TestCleanup_NoOriginUnderApplyAndRemoteSkipsOnceReportsOnce` and `TestCleanupSweep`'s remote-off skip row.

**ImpactSummary:** `Cleanup` keeps its signature and result; only `cleanup.go` and its tests in `internal/fabricengine` change, and `fabriccli`'s cleanup verb is unaffected.
