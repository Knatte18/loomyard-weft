```yaml
lens: code-correctness
outcome: reported
```

Code-correctness lens: I traced each function and branch the diff adds or changes through a concrete case.

**Cases run**
1. `awaitRunLockOrPass` (`internal/pairteardown/skip.go:181`):
   - Free lock: the first probe passes with 0 attempts and returns nil with no sleep. Correct.
   - Held lock, paused, no parent lock: the holder is judged at once and returns nil with no sleep. Correct.
   - Held lock, parent lock live: `ErrDriverBusy`, then the bounded wait; if the lock frees mid-wait it returns nil, otherwise the holder is judged again and refused. Correct.
   - The pause geometry or `HeldBy` read fails: that error is not `ErrDriverBusy`, so it is returned as is. Correct.
   - The context is cancelled: the first probe never sleeps, and the second wait returns the sleep's error. Correct.
2. `judgeRunLockHolder`: the old code with an added return of the read error. Holder unknown with no driver: the paused pass still applies. Correct.
3. `remoteOutcome.failure` (`internal/fabricengine/remoteteardown.go:56`):
   - All nil: nil.
   - `err` set: `err`.
   - `then` fails: `then`'s failure.
   - Only `taskDiscardErr` set: that error.
   - Without a discard error it gives the same answer as the old code. Correct.
4. `runRemoteTeardown` with `DiscardTask` (`remoteteardown.go:85`):
   - The job's steps keep an unlanded task branch on origin (`TaskKept`, not a stopping failure): `failure()` is nil, so the discard runs and deletes it. Correct.
   - The archive step stops on a failure: the discard is skipped, the pending record stays, and the way forward names the cancel re-run. Correct.
5. `discardTaskBranchHeld` / `discardUnderHold`:
   - Nothing of the branch is left locally or on origin: `DiscardRule` returns an empty answer for `LocalTip == ""` after the origin read (`fabriccore/taskbranchdiscard.go:57-60`). `DiscardOriginRule` returns an empty answer when both tips are empty (`:78`). No spurious failure. Correct.
   - The local half fails: the deferred `hold.finish(nil)` calls the no-op release. Correct.
   - `LoadConfig` fails: the error is wrapped and becomes a failed step in the notice. Correct.
   - The nested `inProcessHold` has `childEnds` false and runs the discard job's remote half under the child's lock. Correct.
6. `RemovalJob` `DiscardTask` (`fabriccore/removal.go:473`): it is set only when `Remote` is set, and only on the outer job. The discard runs after `Then`, because `runRemoteTeardown` checks `out.failure()`, which covers `then`. Correct.
7. `FailedTeardownSteps` / `teardownFailures`: a discard failure is listed with `discardRerunWayForward(job)`, which names the cancel command from `job.Rerun`. A discard failure can only occur when `then` had none, so step order holds. Correct.
8. `removeThrough` (`pairteardown/removal.go:24`):
   - `Local` wins.
   - `Remote` with `DiscardTaskBranch` goes to `RemoveDiscardingTaskBranch`.
   - `DiscardTaskBranch` without `Remote` falls to `Remove` with no discard.
   - A review pair is forced to `Local` by `removalOf` (`removal.go:70`), so the child never discards a review pair's branch, matching the cancel's own `review` guard. Correct.
9. `removePairAndBranch` (`battencli/cancel.go:868`):
   - Handed off: returns nil with no origin probe.
   - `ErrPairNotFound`: settles, then discards in process.
   - A failed discard in the child, then a re-run: the pair is gone, so `ErrPairNotFound`; `SettleTeardown` runs, then the in-process discard of the origin branch. Correct.
   - Cancel sets `ExemptGate`, so the child job carries `ExemptPause` and the discard runs exempt, under the child's deferred `SetGateExemptAll`. Correct.
10. Concurrency with a new run of the slug: `add.go:184` takes the slug's teardown lock. A new pair therefore waits for the child's discard and cannot have a same-named branch discarded under it. Correct.

**Findings**

- **LOW · design · `internal/pairteardown/skip.go:187-193`**
  - Under a pause, a run-lock holder doing real non-agent work is now passed at once, and the owned-process end kills it mid-operation. Before, it had up to `runLockWait` to release the lock cleanly.
  - This matters most on the `EndBeforeSessionDown` path (`lym reed down`, `skip.go` `EndBeforeSessionDown`). There the worktree is kept and the run resumes later, so something killed mid-git-operation in the task or records worktree, such as a left index lock or a half-written status record, survives.
  - The new doc comment says the owned-process end reaches the holder "whatever the wait would see". That is not equivalent: the wait could see the lock released by a holder that finished cleanly.
  - Evidence: `skip.go:175-199` (new `awaitRunLockOrPass`); `runLockHolderPasses` (`skip.go`) passes any holder when `paused &amp;&amp; !parentLocked`.

No other correctness defect in the changed functions.

Tool calls:
1. Read `PairTaskBranch` (`internal/fabricengine/pairbranch.go`) and `DiscardRule` / `DiscardOriginRule` (`internal/fabriccore/taskbranchdiscard.go`): needed to run the child-side discard when no task branch is left; the manifest did not include their bodies.
2. Grepped review handling in `internal/battencli/cancelcmd.go` and `Local` requests in `internal/pairteardown`: needed to check whether a review pair's removal could reach the child discard.
3. Read `removalOf` (`internal/pairteardown/removal.go:55-80`) and the cancel's review read (`cancelcmd.go:205-225`): needed to confirm a review pair is forced to local removal.

I created no throwaway repository.
