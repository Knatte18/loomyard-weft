```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to a goal point of the decision record's `## Goal`, and each goal point back to the changes that build it.

## Goal points
The record has no `Added after Discussion` entries.

- G1: the host keeps a cancel function per target.
- G2: a stack dump hook, where `endHolder` writes `runtime.Stack` of all goroutines to the stalled-stderr file.
- G3: when the holder record names the same process, cancel that target's context before trying the lock again.
- G4: a takeover from another process still refuses.
- G5: first check that every blocking call on the pusher's path honours cancellation.

## Changes, each with the goal it traces to

| # | Change | Traces to |
|---|---|---|
| 1 | `runpusher/inprocess.go`: `hostedCancelKey`, `hostedHolders`, a context per pusher, `lockForRun`; `run.go` calls it | G1 |
| 2 | `keepProcessStacks`; `holder.go` comments and the reworded "stacks are kept" log line | G2 (wording forced) |
| 3 | `endHostedHolder`, `hostedHolderReleaseWait`, same-pid branch in `endHolder` | G3 |
| 4 | "Another process" branch and log text in `endHolder` | G4 |
| 5 | `pushUntilLevel` returns the context's error after an attempt that was cut short | G3/G5, forced (a cancel must not read as a failure) |
| 6 | `gitexec`: a cancel kills a remote git command; host probe takes the context; `cmd/lym/main.go` kill-log wording | G5 (wording forced) |
| 7 | `oslock.AcquireWriteContext`, `lock.AcquireWriteLockContext`; used by the remote-refs, push-round and `fabricengine` push locks | G5 |
| 8 | `gitrepo/pushround.go`: cancellable window; a cancelled runner leaves other processes' requests queued | G5 (the second part forced) |
| 9 | `fabricengine`: `SyncOptions.waitBackoff`, reader network context, bolt pull and retry, `coalesceFlagged`, `PushRescue` | G5 |
| 10 | `callEnded`, `failureClassOver`, record suppression, `ErrRescueDeferred` on a cancel | forced by 6 and 9 |
| 11 | Context parameters on `SetStatusPushed`, `writePushed`, `PusherSync`, `RefreshOwners`, `NewDeps`, `parentSeams`, `BoardDoneWrite`, the pre-push check and `runReconciler` | G5 |
| 12 | `context.Background()` at callers outside the pusher, and signature-only test edits | forced by 11 |
| 13 | A hosted pusher's remaining network calls now pass its own pause gate, not the dobby's | forced by 11 (one context carries both). Disclosed under "Behaviour to know in review", and it matches `PATTERN-pair-remote`'s existing rule that only the board's push is held by a pause |
| 14 | Other callers that already passed a context (a claim, a pull) now have a running remote call ended by it | forced by 6 and 9, disclosed |
| 15 | `doc.go` files, `PATTERN-pair-remote.md`, `PATTERN-gitrepo-client-boundary.md` | forced |
| 16 | File-length ratchet 1038 to 1036 | forced by the shorter `pushclassified.go` |
| 17 | New test rows and assertions for takeover, lock wait, remote cancel, round and board push | forced (tests of 1, 3, 6, 7, 8, 11) |
| 18 | Removal of the `lock_test.go` subtest "release succeeds after acquire" | none, see finding 2 |

## Goal points, each with the changes that build it

- G1: 1
- G2: 2
- G3: 3 and 5
- G4: 4
- G5: 6 to 11, built in part, see finding 1

## Findings

**1. MEDIUM, `scope`: goal point G5 is built only in part, and the change description does not name the remainder.**
- **Location:** `internal/pushledger/ledger.go:147` and `internal/boardengine/ownerset.go:324`.
- **Ledger and state locks:** these waits on the pusher's path have no bound and take no context.
  - `pushledger.Update` and `MarkMilestone` take the hub-wide ledger lock with `lock.AcquireWriteLock` (`ledger.go:147`, `:229`), and `List` takes it with `AcquireReadLock`.
  - The `state` read, write and update helpers do the same per file.
  - `Run` reaches them through `markOwed`, `awaitDue`, `recordAttempt` and the parent step.
- **Board retry loop:** the done write's `pushOwnerCommit` gets a plain `time.Sleep` (`board.go`, end of `writePushed`).
  - It sleeps one second between up to 20 attempts (`ownerset.go:30`, `:34`, `:324`).
  - `pushOwnerAttempt` turns `ErrPushLockBusy` into nil, so with the board's push lock held the loop goes on after a cancel. By my reading that is about 37 seconds from attempt 3: 18 one-second lock waits and 19 sleeps at most.
- **What the diff claims instead:**
  - `pattern/PATTERN-pair-remote.md` says "every unbounded lock wait of a pusher ends with the context the pusher runs under". The ledger lock contradicts this.
  - The summary's "Design decisions" name local git, bounded lock waits, local pair removal and the leftover goroutine, but neither of these two.
- **Fix:** pass the context to the board retry sleep. For the ledger and state locks, either pass the context too, or name them as an accepted exception in the summary, `runpusher/doc.go` and the pattern.

**2. NIT, `scope`: an existing subtest unrelated to the goal is removed.**
- **Location:** `internal/lock/lock_test.go`, `TestAcquireWriteLock`.
- "release succeeds after acquire" traces to no goal point, and no traced change makes it stale, since `AcquireWriteLock` and `Release` are unchanged.
- The summary discloses the removal. The claimed cover holds: "acquire after release succeeds" makes the same acquire and checks the same `Release` error. No assertion is lost, so this is a trace gap only.

No other untraced change found.

## Tool calls (3)
1. `git diff --stat`, and the diff of the lock, board, pairteardown, beamcli, gitrepo, runpusher and pattern files: the summarized context no longer held the hunks, which I needed to group them.
2. The diff of `fabricengine`, `loomcli`, and the `gitexec` and `gitrepo` docs and push round: same reason. The output was cut inside `pusherfamily_integration_test.go`, so the rest of that test's hunk and the `doc.go` and `parentseams.go` hunks of `runpusher` were not shown there.
3. The full `summary.md`, the diffs of `cmd/lym`, `hostgate.go`, `runpusher/doc.go` and two test helpers, and the pause lines of `PATTERN-pair-remote.md` at the base commit: my context held only excerpts, and I needed the disclosures and the pause rule for change 13.

I created no throwaway repository.
