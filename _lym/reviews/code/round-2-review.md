---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "The fixer's departure on part (3) holds: the look error now travels in Action.LookErr (fabriccore/anchorchange.go:192 and :272), and runLymDirMove (fabricengine/anchorchange.go:588) reads only action fields, so the error still reaches settleLymDirAfterLanding and undoError through the move's failed outcome. Parts (1) and (2) are made. stepPush emits ActionPush with Path, Ref and SHA from PushSideFacts (fabriccore/pushside.go). The ended branch's tracking-ref drop is ActionRefDelete with Path, Ref and Tracking, which runRefDelete (destroy.go:1879) reads. The rejection retry and the pair push's records push are SeamRejectionRetry and SeamPushSide actions, taking Path and Store from the action. env.push and env.anchor are gone. What runEnv still carries is handles and the verb's injected seams and shared options: fabric, sync, lockPair, notifier, refPushed, retryPush, pushSide and anchorSeams. The prior fix allowed handles and shared plumbing to stay, and a seam's callable was already a runEnv field at the merge base (teardown)."
  - id: F2
    status: resolved
    answer: "UpdateRef is gone from internal/gitrepo; refcreate.go holds only CreateAnnotatedTag, which git refuses over an existing tag. KeepHeldRecords (landing.go:232) calls updateLocalRef, which destroy.go:1643 runs through gitexec beside deleteLocalRef, so the overwrite lives in the one file the destructive guard allows. No new gitrepo method overwrites or deletes a ref: CreateBranchAt passes an empty old value to update-ref, CreateTag refuses an existing tag, and the branch creators refuse an existing branch."
  - id: F3
    status: resolved
    answer: "weftEndedByOrigin (pull.go:734) takes a reader and passes reader.repo as the opener, and so does its other call of weftEndedCandidates (pull.go:515). pushclassified.go:1054 passes its reader. The only gitrepo.New in non-test engine source is snapshotread.go:105."
  - id: F4
    status: resolved
    answer: "The guard now lives in internal/fabricengine/remoterefslock_test.go. It flags every selector named FetchUnderHeldRemoteRefs, called or taken as a value, beside the fetch-literal scan. Its four file:function allowlist entries match the four call sites: originreconcile.go:229, recordsprobe.go:201, remoteleftover.go:156 and :191. RequireNoStale holds them, and the guard passed when I ran it through lym gate test at tier0."
  - id: F5
    status: resolved
    answer: "The ParentResetOverATrackedChangeOnARewrittenPathIsRefusedAtDirtiness row in broadguards_test.go leaves an uncommitted change on landed.txt, a path ResetParentToOrigin rewrites. It asserts CheckDirtiness, an unmoved HEAD and the change kept on disk. It passed at tier1."
  - id: F6
    status: resolved
    answer: "The fixer's departure holds. The ReplaySetsAsideTheCommitOfARunOriginEnded row in TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection asserts three things after PushPairAnchored's replay. refs/tags/set-aside/ended-run/<12 hex> points at the ended run's local commit, that run's record is gone from the records worktree, and the other local commit landed on origin. It passed at tier1."
  - id: F7
    status: resolved
    answer: "The fixer's reason holds. CommitRecordsPaths, ExcludeAnchoredDir, HoldRecordsWriteLock and CommitShortname are reached only from exported entries outside any rule run: MarkBeam, CommitAnchoredPaths, ideengine, pairteardown and fabriccli. The rule-run sites the finding named, PathTracked's internal path and pullPairSide, take the run's reader."
---

All seven prior findings are resolved, and this round raises no new finding.

The focus questions, each settled from the diff as it stands:

1. `runEnv` and `runLymDirMove`.
   No registry runner takes a push branch, a pair push's side or an anchor change's look error from the env any more.
   Each one is a field of the action the core emits: `Ref`/`SHA`/`Path` on `ActionPush`, `Store`/`Path` on the seam calls, and `LookErr` on `ActionLymDirMove`.
   The code side's rejection retry still runs `pushJob.repushOverOriginContained` through the `env.retryPush` closure,
   which reads the job's branch, ceiling and prime flag rather than the action's `Path`.
   That is the seam the verb injects, the same shape as the `teardown` seam at the merge base, and the prior fix allowed it ("seam actions whose runner input is a field of the action").
   `env.sync` carries `SyncOptions`, whose `BackoffSleep` and `Notifier` are handles, not data the core can hold.
   I judge neither a defect.
2. `UpdateRef` and `KeepHeldRecords`.
   `UpdateRef` is gone.
   The overwrite lives in `destroy.go`'s `updateLocalRef`, which the destructive guard's per-file allowlist covers.
   No gitrepo method this diff adds moves, overwrites or deletes a ref.
3. `TestDestructionGate_RefusesOrActsPerCheck` has the requested dirtiness row on a tracked-on act (`ResetParentToOrigin`), and it passes.
4. The set-aside tag after a replay is asserted by an engine row in the broad pair push test, and it passes.
5. Every repository open in the engine goes through `(*snapshotReader).repo`, including the opener `weftEndedCandidates` takes.
   Every `FetchUnderHeldRemoteRefs` reference is either allowlisted with its reason or would fail the moved guard.
   The non-test engine source holds no `gitexec` run outside `destroy.go` and `housekeeping.go`,
   and no `.ResetHard(` outside `destroy.go`; `gitexec.IsTransportFailure` is the only `gitexec` call elsewhere.

Checks run: `lym gate test ./internal/fabricengine` at tier0 for the remote-refs lock guard,
and at tier1 for `TestDestructionGate_RefusesOrActsPerCheck` and `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`; all passed.

## Rejected

- The guard's move from `cmd/lym/remoterefslock_test.go` into `internal/fabricengine` is a change outside fabric beyond the allowlist updates D8/D9 name.
  The guard and its subject are unchanged and still run, so the move is not BLOCKING, and an incremental round raises nothing below that.
