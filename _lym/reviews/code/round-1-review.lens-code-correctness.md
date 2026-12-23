```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the functions, branches and error paths the diff changes.

## List: what I ran

**`runpusher`**

| Function or branch | Case | Result |
|---|---|---|
| `spawnOrHost` | the pusher body panics; the host's context has already ended | correct |
| `lockForRun` | not hosted, lock error, not acquired, or re-taken with an ended ctx in `Run`'s second pass | correct; the entry is deleted before the unlock |
| `endHostedHolder` | no cancel stored, probe error, or holder ends in time | correct |
| `endHostedHolder` | the holder is in a step the cancel does not end | wrong, finding 2 |
| `endHostedHolder` | two takeovers race | misreports, finding 3 |
| `keepProcessStacks` | stacks exactly fill the buffer; the write fails | correct |
| `endHolder` | same pid, another pid, or a stale start time | correct |
| `noteTakeoverFailed` | holder read fails; holder is in process | correct |
| `pushUntilLevel` | push succeeds as ctx ends; push fails as ctx ends | correct |
| `noteDeclined` | err with an ended ctx | correct |
| `settleParent` and `SettleRefused`, now cancellable | cancel during `Fetch`, `Refresh`, `DoneWrite` or `PushTip` | correct |
| `settleParent` and `SettleRefused` | cancel during `HandOver` | wrong, finding 1 |

**`gitexec` and `gitrepo`**

| Function or branch | Case | Result |
|---|---|---|
| `runAttempt` | ended ctx before the start, cancel mid-run, stall then cancel, or success as the cancel arrives | correct |
| `runSpawning` | EAGAIN, then a cancel | correct; the retries' delays are short |
| `noteHostOutcome` | cancelled call | correct; it records nothing |
| `pushManyInRound` | cancel in the lock wait or in the window | correct; only its own requests are removed |
| `runPushRound` | cancel in a batch with other processes' pushes | correct; they stay queued |
| `runPushRound` | cancel in a later URL group | an own push already answered is reported as cancelled, but it only stays owed, so this is harmless |
| `pushBatch` | cancel in the lone re-push | correct |

**`oslock`**

| Function or branch | Case | Result |
|---|---|---|
| `AcquireWriteContext` | background ctx, ended ctx, both select cases ready, or late acquisition | correct |

**`fabricengine`, `boardengine` and `loomcli`**

| Function or branch | Case | Result |
|---|---|---|
| `failureClassOver`, `callEnded`, `job.record` | rejection joined with a cancelled retry or a cancelled judgment fetch | correct; transport class, unrecorded |
| `checkOrigin` | cancelled lookup | correct; it goes on unchecked and the push then fails on the ended ctx |
| `recordsSideNotLanded`, `recordOwedRecordsPushOnBranch` | cancelled lookup | correct |
| `waitBackoff` | cancel mid-delay | correct |
| `acquirePushLock`, `coalesceFlagged`, `acquirePushAndWriteLocks` | cancel in the wait | correct; flags are kept and nothing leaks |
| `fetchForPull` | cancelled fetch | correct |
| `PushRescue` and `pushPastStop` | cancelled push | correct; no alarm |
| `guard` | cancelled reconcile | returns nil, so the push still starts; see finding 2 |
| `pushOwnerCommit` | cancel in attempts 1 and 2 | correct |
| `pushOwnerCommit` | cancel from attempt 3 on, with the push lock held | keeps retrying; see finding 2 |

## Findings

**1. MEDIUM, design. A cancel during a hand-over records a refused push.**
- **Location:** `internal/runpusher/parent.go`, `payOwedSteps` (the `p.HandOver` branch), reached through `settleParent` and `SettleRefused`.
- **Summary:** A takeover that cancels a landing or beam pusher during a hand-over writes a held-back failed-push record and posts its notice. The pusher that took over then declines the push.
- **Trace:**
  - `HandOver` runs under `network` (`internal/loomcli/pusher.go`, both `deps.Parent.HandOver` assignments), so the cancel makes it return an error wrapping `context.Canceled`.
  - `payOwedSteps` turns any `HandOver` error into `held.add("the run … was not handed over …")` and returns a nil error.
  - `settleParent` checks ctx only on entry. It sees `held.standing()` and calls `RecordRefusal`.
  - `RecordRefusal` calls `fabricengine.RecordPushFailure` with class `PushFailureHeldBack` and the installed notifier (`internal/runpusher/parentseams.go`, `RecordRefusal`). No `callEnded` check stands on that path.
  - `pushUntilLevel`'s ctx check comes only after `attemptPush` returns, so it is too late.
  - `PushFailureHeldBack` is not an owed class (`internal/fabriccore/failedpush.go:178`). `TargetRefused` therefore holds, and the new pusher stops with `reasonRefused` until a dobby settle clears the record.
- **Contradicts:** the change description's claim that a push so ended "writes no failed-push record or notice".
- **Fix:** in `payOwedSteps`, return a hand-over error that the end of the call caused as `owed(err)`, or have `settleParent` and `SettleRefused` return ctx's error before `held.record`.

**2. MEDIUM, design. The release wait is no longer than the steps a cancel leaves running.**
- **Location:** `internal/runpusher/inprocess.go`, `hostedHolderReleaseWait` and its comment.
- **Summary:** A cancelled holder can need more than a minute to let go. The takeover then fails, the owed entry says a restart is needed, and new starts are held for an hour (`TakeoverFailedAt`, `internal/runpusher/start.go`, `start`).
- **Evidence:** the comment names a half-minute lock wait and the pipe wait as the longest steps. That is wrong in three ways:
  - A standing host wait naps for up to `ProbeInterval`, one minute, through `time.Sleep`. `Cancelled` is read only before a nap (`internal/hostwait/hostwait.go`, `Wait` and `Machine`). This one step can use the whole wait.
  - Bounded waits add up. After a cancel in the reconcile, `guard` returns nil ("pushing unchecked", `internal/loomcli/prepush.go`). `attemptPush` does not check ctx before `deps.Push()` (`internal/runpusher/run.go:843`). `PushPairAnchored` can then wait 30 s for the teardown lock and 30 s for the push lock (`internal/fabriclayout/pushtypes.go:137`).
  - `pushOwnerCommit` reads `ErrPushLockBusy` as nil and sleeps through `time.Sleep`. With the board's push lock held, a done write repeats a 1 s lock wait and a 1 s sleep for up to 20 attempts (`internal/boardengine/ownerset.go`, `pushOwnerCommit` and `pushOwnerAttempt`).
- **Not driven:** I traced this in the code and did not reproduce a timeout. The second and third cases need another holder on those locks.
- **Fix:** make the host nap end with ctx, check ctx in `attemptPush` after the guard and in `pushOwnerCommit`'s loop, and correct the comment or lengthen the wait.

**3. LOW, design. Racing takeovers can blame or cancel the wrong holder.**
- **Location:** `internal/runpusher/inprocess.go`, `endHostedHolder`.
- **Summary:** The function never checks that the lock's holder is still the one judged stalled.
- **Evidence:**
  - While takeover B waits for stalled holder A, another start still reads the lock as stalled and spawns C (`internal/runpusher/start.go`, `start`).
  - If B wins, C keeps polling B's live lock until its minute ends. It then logs that the stalled pusher "was cancelled inside this process and did not end; a restart of this process frees the lock", which is false.
  - If B stores its cancel between C's `holderStalled` read and C's `hostedHolders.Load`, C cancels the healthy B. That window is very small.
  - Neither case loses a push: the entry stays owed, and `lockOrTakeOver` reads the holder again before it writes a failed takeover.
- **Fix:** compare the holder record's `Since` with the one judged stalled, before the cancel and before the warning.

## Tool calls

1. One read-only grep and `sed` batch. It covered `attemptPush`, the tail of `parentSeams`, `WaitUncovered`, `runReconciler`'s options, `acquirePushAndWriteLocks`, `waitBackoff`, `callEnded`, `hostgate.go`, `StatusPushLockWait`, `IsOwedClass` and `afterOwnerPush`. My context held these only as summary lines or not at all.

I created no throwaway repository.
