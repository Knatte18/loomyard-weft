---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/bolt.go#readUpstream
    summary: A Bolt pull over a board branch whose remote-tracking ref was pruned now ends quietly with no error, where it returned the upstream read's error before
    fix: "In boltPullSteps.readUpstream (internal/fabricengine/bolt.go), read the upstream through the reader's handle with `upstream, err := reader.repo(s.b.path).UpstreamSHA()` instead of `reader.upstream(s.b.path)`, and restore the old switch: `case errors.Is(err, gitrepo.ErrNoUpstream):` leaves the facts as they are, `case err != nil:` sets s.facts.UpstreamErr, and `default:` sets s.facts.HasUpstream, s.facts.Upstream = true, upstream. Keep or re-add the `errors` import in bolt.go. Repo.UpstreamSHA (internal/gitrepo/blobread.go:458) returns an absentUpstreamRefError, which satisfies errors.Is(err, gitrepo.ErrRefNotFound) but not ErrNoUpstream, for a pruned tracking ref. fabriccore.BoltPullVerdict (internal/fabriccore/boltpull.go:147) then returns that error as the outcome, as it did at the review base. Repo.Upstream returns ok=false with a nil error for the same state (internal/gitrepo/refreads.go:126-128)."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/replay.go#parentHoldsTaskWorkAt
    summary: Three exported reads that the run reader calls (OriginParentHoldsTaskWork, ParentHoldsTaskWork and HeadContains) still read HEAD and refs through their own handles, not through a reader built for the call, as the goal asks of the run listing's reads
    fix: "In parentHoldsTaskWorkAt (internal/fabricengine/replay.go), build `reader := newSnapshotReader(l.HubPath, nil)`. Read the unmarked task head with `reader.headCommit(pairLocation.WorktreePath())` instead of `pair.code.CurrentSHA()`. Replace the origin-ref existence check `pair.code.RefSHA(parentRef)` with `tip, err := reader.refTip(pairLocation.WorktreePath(), parentRef)`: return the error when set, and false when tip is empty. Keep `pair.HoldsWork(parentRef, taskHead)` as it is. In HeadContains (internal/fabricengine/warpforward.go), build `reader := newSnapshotReader(\"\", nil)`, take `repo := reader.repo(worktreePath)`, and read the head with `reader.headCommit(worktreePath)` instead of `repo.CurrentSHA()`; headCommit returns gitrepo.ErrNoCommits for an unborn branch, as CurrentSHA does. Both functions are unexported or keep their signatures, so no caller changes (D9)."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/broadlocks_test.go#TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited
    summary: No test catches merge's locked dirty check answering from the status the reader cached before the lock; a tracked change made during the wait would then read as clean and the merge would run over it
    fix: "In TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited (internal/fabricengine/broadlocks_test.go), or in a row beside it in the same test, also write a change to a tracked file of the code checkout while merge-in waits on the records write lock. Assert that the merge is refused at the dirty guard and that the code checkout's HEAD and the changed file are left as they were. Unverified: whether the test's wait hook can write to the code checkout before the lock is released; I did not read the test's body."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:23
    summary: The change description says the classified push's side read is asked before and after the lock, but PushSide runs with no lock and asks the field twice in the under-lock phase and once in the origin phase
    fix: "In _lym/landing/summary.md, replace the bullet `the classified push's side read, which the rule asks before and after the lock.` with `the classified push's side read, which the rule asks twice in the under-lock phase, for the branch and for the unpushed commits, and again in the origin phase.` (see internal/fabriccore/pushside.go:324, :359 and :406, and internal/fabricengine/pushclassified.go:202, which passes a nil lock)."
---

### [MEDIUM] A pruned board tracking ref no longer fails the Bolt pull

**Location:** `internal/fabricengine/bolt.go#readUpstream`

**Issue:** At the review base, `readUpstream` read `s.repo.UpstreamSHA()`.
For a board branch whose upstream is configured but whose remote-tracking ref is gone, that call returns an error wrapping `gitrepo.ErrRefNotFound` (`internal/gitrepo/blobread.go:484-488`).
The error reached `s.facts.UpstreamErr`, and `fabriccore.BoltPullVerdict` returned it as the pull's error (`internal/fabriccore/boltpull.go:147-150`).
The diff reads through `reader.upstream`, which calls `Repo.Upstream`.
`Repo.Upstream` answers `ok=false` with a nil error for a missing tracking ref (`internal/gitrepo/refreads.go:126-128`).
The facts therefore read "no upstream", the rule ends at `!facts.HasUpstream`, and the verdict is an empty outcome: the read failure is swallowed.
D8 keeps which refusals a verb makes, and the error types callers see; this changes a failing pull into a quiet one.

### [MEDIUM] The run listing's parent-holds and head-contains reads build no reader

**Location:** `internal/fabricengine/replay.go#parentHoldsTaskWorkAt`

**Issue:** The goal asks that "the exported reads no verb runs through `runRule`, the run listing's among them, use the reader built for the call".
`internal/pairteardown/runread.go:212-227`, the run reader, calls `fabricengine.HeadContains`, `fabricengine.OriginParentHoldsTaskWork` and `fabricengine.ParentHoldsTaskWork`.
`OriginParentHoldsTaskWork` sits in the new `snapshotorigin.go` beside the converted origin reads, but it and `ParentHoldsTaskWork` still go through `parentHoldsTaskWorkAt`.
That function reads HEAD and a remote-tracking ref through `pair.code` (`replay.go:234-271`), and `HeadContains` opens `gitrepo.New` (`warpforward.go:85-86`).
These are HEAD and ref reads, the kind the reader serves in process with its ref-storage fallback.
The diff converts every other exported read of the moved files but leaves these.

### [MEDIUM] The status cache's phase bound has no test on merge's locked dirty check

**Location:** `internal/fabricengine/broadlocks_test.go#TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited`

**Issue:** The diff adds a per-phase cache of worktree status to the snapshot reader (`snapshotread.go:120-149`).
Merge reads the code checkout's dirt before the write lock and again under it (`fabriccore/mergeflow.go:235`, `:252`).
If the cache were not dropped at the phase change, the locked read would answer with the pre-lock status.
A tracked change made while the merge waited would then pass the dirty guard, and the merge would run over uncommitted work.
The interleaving test commits during the wait and asserts the recorded starts, but never makes the tree dirty.
No test would fail if the bound broke.

### [LOW] The change description misstates when the classified push reads its side

**Location:** `_lym/landing/summary.md:23`

**Issue:** The description lists "the classified push's side read, which the rule asks before and after the lock" among the cursor fields.
`pushJob.run` passes a nil lock to `runRule` (`pushclassified.go:202`).
`stepPush` asks `FieldPushSide` in `PhaseUnderLock` twice, for the branch and for the unpushed commits (`fabriccore/pushside.go:324`, `:359`), and `judgePushOrigin` asks it in `PhaseOrigin` (`:406`).
The diff's own comment on `pushJob.reader` states this correctly; the description does not.

## Rejected

- code-scope F2 (landing not read through one reader, `landingchain.go`): at the review base, the verbs that passed a per-verb read to `runRule` through `snapshotRead` are exactly the ones the diff converts (anchor change, bolt pull, code-tip settle, commit, handover, hub pull, merge and its lifecycle, pair branch, parent tips and fast-forward, pull, anchored push's records-side landing, classified push, replay). `landingchain.go` runs no rule and keeps no read closure. The goal's "landing" matches the records-side landing rule, which the diff converts.
- code-scope F3 (`CodeDirAt`, `ExportCodeTreeAt`, `CodeFileAt` moved to `fabric.go` unchanged): these read a tree or a file at a revision the caller names, not a ref, HEAD, upstream or status. The reader holds no field or bound for such a read, so building one for the call would change nothing it reads.
- code-correctness F1 is kept as F1, raised from LOW to MEDIUM. I read `BoltPullVerdict`, which the fork had not read: it returns `UpstreamErr` as the pull's error, so the change turns a failing pull into a quiet one.
