```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each added or changed function and error path of the diff against a concrete case, read-only.

**List (function or branch: case run → verdict)**

- `Store.Join`: standing failed, conflict or landed outcome, same or moved head → correct.
- `Store.Entries`, `Read`, `SetOutcome`, `Remove`, `Prune`, `removeRecord`: absent directory, entry or lock, dead or live owner → correct.
- `Store.Backstop`: death before the move, between ledger writes, or between the ledger and outcome writes; upstream already holds the commit; member with no entry → correct.
- `Finalize.Call` loop, `mergedForConflict`, each nil return of `landUnderLock` → each pass makes progress; correct.
- `mergeUnlocked`, `landedOnParent`, the rebase of the attempt record → correct.
- `joinQueue`: needs GitHub, failed read, outcome kept → correct for the writes. See F1 for what the missing outcome allows.
- `actOnOutcome`: held, failed, conflict, landed on or off the parent, no entry → correct.
- `landUnderLock` step 1d: a run with a pending fixer change → **wrong (F1)**.
- `landHeld`, `ownLandingCommit`: entry commit, newest trailer, parent-head fallback, `commit^1` passed to the git-CLI diff reads → correct.
- `takeBatch`: own entry absent, size 1, dead, paused or moved member, `MemberDeps` error → correct apart from F1 and F2.
- `leadBatch`: leader conflicted or held, fewer than two commits, rebuild bound, unjudged result → correct.
- `bisectBatch`: chains of 2, 3 and 4; culprit first, middle and last; moved head after bisection → indices correct.
- `failAsCulprit`: failed and spent entries; a timeout writes no record, as the solo gate does → correct.
- `gateChainCommit`: checkout failure, gate error, restore refused on dirt, existing base file → correct.
- `removeDetachMarker`: detached, on branch, failed state read → correct.
- `judgeMember`: unreachable origin, each seam error, pull-request resolver → left out; correct.
- `landPrefix`: moved head, `MoveCodeTo` false, guard error, other error, ledger write failure, pushes skipped, `FirstParent` failure → correct.
- `verifyGate.checkResult`, `newBatchGate`: rerun, no command → correct.
- `parentMergeTip` backstop, `BatchSize`, retired key → correct.
- `BuildLandingChain`, `MergesClean`, `MoveCodeTo`, `NewestLandingOf`, `WriteCommitTree`: unresolved ref, held, conflict, detached, dirty, non-descendant → correct.
- `Checkout*`, `ReadDetachState`, `RestoreDetached`, marker verbs: dirty, no marker, deleted branch → correct.
- `pushClassified`, `readLocalBranch`, `RefusedPushStands`, `parentHoldsTaskWorkAt` with a marker → correct.
- `restoreUnderRunLock`, `Run`, `Step`, `resumeRestore`, `detachedStop`: done, no status file, restore error, at Finalize → correct.
- `landingBranches`, `landingDeps` fills, `memberLandingDeps`, `judgeOnlyReconciler`, `queueBackstop` → correct.

**Findings**

**F1. BLOCKING, design: a batch lands a fixer change that was never let through.**
- Location: `internal/landingshed/finalize.go:607-633` (step 1d) and `internal/landingshed/finalize_batch.go` (`takeBatch`, `judgeMember`, `landPrefix`).
- Cause: only `gateAndFix` → `judgeFixerChange` enforces the fixer caps, the fix review and the operator's acceptance (`finalize.go:1257-1303`, `1404-1468`). The batch path never calls either, and neither `takeBatch` nor `judgeMember` reads the member's fixer attempt record.
- Which runs: only a batch bisection sets `failed`. A run that gates alone with no outcome (a batch of one) and fails its gate keeps no outcome through its fixer and every halt (`finalize_queue.go:75-90`; `landingqueue/queue.go` `Join`).
- Case run:
  1. Run A is alone in the queue and its gate fails.
  2. Its fixer makes an over-cap change and the fix reviews reject it until `haltReviewCapped` (`finalize.go:1474`).
  3. A is resumed without `lym loom circling accept`. The contract at `finalize.go:1249-1251` says the fix reviews run afresh.
  4. Run B is queued by then, so `len(members) > 1` and A leads a batch.
  5. The batch gate passes, `landPrefix` moves the parent over A's head, and `pushParent` removes the attempt record (`finalize.go:1185`).
- Result: the rejected over-cap change is on the parent with no review and no acceptance.
- Same bypass: A as a member of B's batch; a resume after `fixReviewEndChanged` (`finalize.go:1448-1452`); a resume after a fix-review spawn error; pending fix-review findings with a turn left.

**F2. MEDIUM, design: a run whose own gate just failed is still batchable while its fixer works.**
- Location: `internal/landingshed/finalize.go:1348-1349` (`runFixer` frees the lock); `internal/landingshed/finalize_batch.go:82-100` (`takeBatch`).
- Case run: A fails its own gate as a batch of one, with outcome none. `runFixer` frees the lock. Until the fixer commits, A's owner is live and its task head still equals `entry.TaskHead`, so leader B takes A as a member.
- Result if B's gate fails: B spends bisection gates and sets `failed` on A while A's fixer is already working on it.
- Result if it passes (an intermittent failure): B lands A's old head while A's fixer session is still editing that task branch.
- The culprit path is protected by the `failed` outcome (`finalize_batch.go:208-211`); this path sets none.

Noted outside my lens, not verified: `ffWorktree` in the pre-push reconcile (`internal/fabricengine/originreconcilemoves.go`, `ffWorktree`) diffs and fast-forwards `HEAD`, and I did not establish whether it can run on a worktree detached for a batch gate.

**Tool calls**
1. Grep of the `RecordLandedSize`, `ChangedPaths`, `RecordLanding` seams and `ResolveSHA`: whether `commit^1` is accepted was not in context.
2. `DiffSize`, `diffNames`, and a grep for reconcile moves: whether those reads go through git was not in context.
3. `ffWorktree`, `readBranch`, `judgeAgainstOrigin`: the reconcile's behaviour on a detached worktree was not in context.
