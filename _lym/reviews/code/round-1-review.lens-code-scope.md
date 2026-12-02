```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry (`## Goal`).

The answer key is the decision record alone. There is no `_lym/plan`, and the record holds no `Added after Discussion` entries.

**Goal points**
- G1: each engine git-output parse becomes an `internal/gitrepo` typed read, and the engine callers call it.
- G2: destroy.go's parsed reads move to gitrepo; its destructive git calls stay.
- G3: a read moved into gitrepo removes only a temporary directory it made through `lymtemp`.
- G4: a moved parser takes no engine test with it, and gains a gitrepo test only where no gitrepo test reaches it.
- G5: one `rev-list --left-right --count A...B` read replaces the engine's paired `IsAncestor`, `CommitsNotIn`, `HasUnpushed` and `HasUnpulled` reads of one pair; those methods stay.
- G6: each new read that runs git joins `gitrepoPinnedRunBoundMethods`.
- G7: D8 and D9 bounds hold: what each verb leaves and the exported API stay.

**Per change**
- C1 `gitrepo.AheadBehind` and `ancestry_integration_test.go` → G5.
- C2 typed reads in `refscan.go`, `remotelisting.go`, `revwalk.go`, `statusreads.go`, `treereads.go`, `worktreelist.go` and `gitreads_integration_test.go` → G1 and G4.
- C3 `runCheckedStdin`, `runCheckedEnv` and `runCheckedWithin` in `gitrepo.go` → forced by C2: some reads need stdin, a temporary index or a deadline.
- C4 `cmd/lym/gitrepoboundary_test.go`, both the pinned list and the generalisation to every runner → G6, and the rest forced by C3.
- C5 removal of the `worktreetree.go` entry in `cmd/lym/destructiveguard_test.go` → forced by the `WorktreeTree` move (G3).
- C6 `gitrepo/doc.go` and `pattern/PATTERN-gitrepo-client-boundary.md` prose → forced: rule and package docs that C2 and C3 made stale.
- C7 fabriccore signatures moved from git text to typed input → forced by G1, so no git text reaches the core. Changed: `UncommittedPaths`, `UnsettledMoveSource`, `AnchorMoveSource.Staged`, `RecordsStoreClaim` with `ConfigSetting`, `ParseOriginLayout`→`OriginLayoutOf`, `TrackingValues` with `TrackingEntry`, `ParseTrailerScanRecord`→`WarpSHATrailerOfCommit`. No caller outside fabric references the removed names (handler's grep), so D9 holds.
- C8 engine call-site rewrites in add, addadopt, anchormarker, anchormove, anchortarget, archive, checkout, cleanup, cleanupremotewarp, clone, codetipsettle, configchanges, detach, dirtiness, gitexclude, hook, index, integrateweft, landing, leftovers, linechange, originreconcile `lsRemoteHeads`, originreconcilemoves `pathsChangedBetween`, ownerarchive, parenttips `ChangedPathsBothSides`, pathtracked, pull `readWarpRewrite`, pushclassified, pusherreads, reconcile, recordsgit, recordslayout, recordsprobe, recordsreads, reflog, remoteleftover, remove, replay, resetsubpathcheck, snapshotread, snapshotuncommitted, status, taskpatch, worktreelist and worktreetree → G1. Reads that only interpret git's exit status are traced here too, since that is git's answer parsed: `holdsCommit`, `hubCloneCompleted`, `ExcludeAnchoredDir`, `RecordsBranchHasUpstream`, `sharesHistory` and the `ls-remote HEAD` probe.
- C9 destroy.go: `checkArchivedTip`, `checkUnlandedRemoteTip`, `checkUnlandedWork` with `mergeChangesNothing`, `ignoresEveryPath`, `withdrawUnansweredSeedPush`, `untrackedOnPaths`, `keepArchiveTag`, `restoreMovePathsToHead` reads and `describeCommits` → G2. The destructive calls at destroy.go:1556, 1613 and 2082–2136 stay.
- C10 one pair count in mergeguards `readSyncClass`, originreconcile `judgeBranch`, originreconcilemoves `reconcileRecordsBranch`, parenttips `runParentTips`, handover `readOwedTipAncestry`, taskbranchdiscard `readAncestry` (through `ancestryBothWays`) and pull `primeAheadByOwedTips` → G5.
- C11 commit fixes 3d8931860 (worktree path compare in a test), b11d8d31f (comment line breaks) and 71d60686f (test assertion) → forced by C2 and C8.
- C12 the `Config`-unset error in pushclassified `refuseUnseededBoard` → forced by C2: the typed `Config` returns `found=false` where the old exit-1 error came from.

**Per goal point**
- G1: C2, C7, C8.
- G2: C9.
- G3: C2 (`WorktreeTree` through `lymtemp`) and C5.
- G4: C2. No engine parser test existed at the base, so none was carried.
- G5: C1 and C10. Partly unbuilt; see the finding below.
- G6: C4.
- G7: no change breaks it. Exported fabricengine signatures are unchanged, and the only changes outside fabric are in gitrepo, which the goal licenses, and in the cmd/lym guards, which C3 and C5 force.

**Findings**

1. MEDIUM, class `scope`. Location: `internal/fabricengine/reflog.go:40`, which drives `internal/fabriccore/rewrite.go:75-79`. G5 is partly unbuilt: one pair is still read with two `IsAncestor` calls instead of one count. `classifyRewrite` passes `repo.IsAncestor` into `fabriccore.ClassifyRewrite`. For each earlier reflog value, that function asks `isAncestor(value, originHead)` and then `isAncestor(originHead, value)`, so the same pair is read both ways. This is the engine's git reading one pair through two calls. It needs no commit list, so `AheadBehind` could answer both questions. The diff leaves it unchanged, and the change description's "Where the engine asked a pair of ancestry questions about the same two commits … it now asks this once" does not hold here. Evidence: `rewrite.go:65`, `:75` and `:79` (grep output); `reflog.go:40`.

I found no unrequested scope. Every other remaining paired site needs a commit list for at least one side, so it stays outside what G5 asks to replace: pull.go:455/458 (`Ahead` used at pull.go:300 and 498), replay.go:333/340, bolt.go:430/433 (`Ahead` used at bolt.go:439), and pushclassified.go:1028/1048. The pusherreads.go:154/163 and 208/216 calls read different repositories, not one pair.

I created no throwaway repositories.

Tool calls:
1. One Bash call: `ls _lym/plan`, a grep for `Added after` in the record, a grep of `ClassifyRewrite`'s ancestry calls, the `readLocalBranch` callers and bolt's use of `Ahead`/`Behind`. My context had not shown whether a plan or added entries existed, the body of `ClassifyRewrite` (a G5 pair candidate), the `readLocalBranch` call pattern, or how bolt uses its lists.
