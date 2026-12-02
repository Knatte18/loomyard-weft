---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "boltPullSteps.readUpstream (internal/fabricengine/bolt.go) reads reader.repo(s.b.path).UpstreamSHA() again. For a pruned tracking ref, Repo.UpstreamSHA (internal/gitrepo/blobread.go:484-488) returns absentUpstreamRefError, which is not ErrNoUpstream. That lands in s.facts.UpstreamErr, and fabriccore.BoltPullVerdict (internal/fabriccore/boltpull.go) returns it as the outcome's Err, as at the review base. Repo.Upstream (internal/gitrepo/refreads.go:126-128) would have answered ok=false with a nil error instead."
  - id: F2
    status: resolved
    answer: "parentHoldsTaskWorkAt (internal/fabricengine/replay.go) builds newSnapshotReader(l.HubPath, nil), reads the unmarked task head with reader.headCommit, and probes the origin parent ref with reader.refTip, returning false for an empty tip. HeadContains (internal/fabricengine/warpforward.go) reads HEAD with reader.headCommit through a reader built for the call. pair.HoldsWork(parentRef, taskHead) stays as the fix asked."
  - id: F3
    status: resolved
    answer: "The fixed-differently disposition is accepted. MergeInRule asks FieldMergeDirty before the lock (mergeflow.go:235) and again under it (:252). mergeRefusal raises the worktree-dirty guard from Locked.DirtyPaths alone (:615-616). Both reads share one statusKey (UntrackedNone, no pathspec). Without the phase-change clear in snapshotReader.read, the locked read would answer clean from the cache, no MergeGuardError with WorktreeDirty would come back, and the test's errors.As assertion would fail. parkOnHeldLock waits on AwaitLockWaitForTest, so the write lands after the pre-lock read. The test passes under lym gate test --tier 1."
  - id: F4
    status: resolved
    answer: "The summary bullet now says the side read is asked twice in the under-lock phase and again in the origin phase. That matches stepPush (pushside.go:324, :359) and judgePushOrigin (:406, with the :409 reread after a wait). It claims no lock, which fits pushJob.run passing a nil lock to runRule."
---

This is an incremental round over the fixes to F1–F4.
Each prior finding is resolved, and the changed hunks in `bolt.go`, `broadlocks_test.go`, `pull.go`, `replay.go` and `warpforward.go` raise no new BLOCKING finding.

Focus verdicts:

- `readUpstream`: not a defect.
  A pruned board tracking ref yields an `UpstreamErr`, and the pull returns it through `BoltPullVerdict`.
- `parentHoldsTaskWorkAt` and `HeadContains`: their HEAD reads and the origin-ref probe go through a reader built for the call.
  `HoldsWork` still resolves `parentRef` through the pair's own `code` handle (`ResolveSHA`, go-git), and `markedBranchTip` builds a second reader.
  The prior fix asked to keep `HoldsWork` as it is.
  An incremental round raises only BLOCKING findings, and this ref read is unchanged from the base, so it is noted here and not raised.
- The merge-in dirty check under the lock: the test would fail if the status cache survived the phase change; see the F3 entry.
  `runRule` calls `reread` after every action list, which clears the cache, so `status`'s doc ("again only after an action list") holds.
- The summary's account of the classified push's side read matches `stepPush`, `judgePushOrigin` and the nil lock `pushJob.run` passes.

## Rejected

- `pushClassified` no longer sets `job.repo` at construction, and `reader()` sets it later.
  The early-return path for a standing detach marker calls only `job.fail`, and `record` does not touch `j.repo`, so no nil handle is read.
- Several field reads still call `CurrentSHA` or `CurrentBranch` on the reader's handle, not `headCommit` or `headRef`, for example `readWarpFetch` in `pull.go`.
  These reads lack the non-`files` ref-storage fallback, but they behave as at the base, and none is a BLOCKING regression on a changed hunk.
