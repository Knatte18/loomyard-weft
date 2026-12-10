```yaml
lens: code-correctness
outcome: reported
```

The task was to check the correctness of every function and branch the diff adds or changes. Every function and branch I ran gives the right result. Three LOW findings remain, all on the ledger clear or the pause gate.

**Function or branch, case run, result:**
- `nextDue` (`internal/runpusher/run.go:549`):
  - Board with `LastAttempt` zero: `due = now`, so `awaitDue` doesn't wait and the push goes. Correct.
  - `LastAttempt` set, interval 60s, `now` before `LastAttempt+60s`: it waits once. The next pass reads `now' ≥ LastAttempt+60s`, gets `due = now'` and pushes. Correct.
  - Records target past max age: `later(now, FirstOwed+maxAge) = now`, so it pushes. Correct.
  - Records target with a milestone since `FirstOwed`: `due = now`, so it pushes. Correct.
  - Every branch now compares against the same clock read as its caller.
- `awaitDue` `PushNow` branch: unchanged and correct.
- `coalescePush` (`internal/fabricengine/coalesce.go:30`):
  - Wait 50ms with the lock held: `AcquireWriteLockWithin` returns `(nil, false, nil)` on `DeadlineExceeded`, `coalescePush` returns `ErrPushLockBusy` and the step never runs. Correct.
  - Wait 0 (`LockWaitUnbounded`): blocking acquire, same as before. Correct.
  - Acquire error: `acquirePushLock` already wraps it as "fabricengine: acquire push lock: %w" (`pushanchored.go:133,141`), so returning it bare loses no context. Correct.
- `ErrPushLockBusy` in the runpusher: `Owed` → `IsPushOwed`, which checks `errors.Is(err, ErrPushLockBusy)` (`pushanchored.go:51`). `recordAttempt` takes the owed, non-network branch and doubles the interval. No failed-push record and no notice. Correct.
- `PusherSync`: `pushLockWait` 0 uses `StatusPushLockWait`; set to 50ms it uses 50ms. Correct.
- `Sync`:
  - `skipGit`, `skipPush`, or a `syncBoard` error all return before `settleOwedPush`. Correct.
  - A successful push runs `settleOwedPush`, and its error is returned (finding 2).
- `settleOwedPush`:
  - Uncommitted change, or a commit origin lacks: the entry is kept. Correct.
  - No entry: nothing is written. Correct.
  - Board entry present and other entries still owed: the entry is removed and the clear time is not written. Correct.
  - Board entry was the only owed one: the clear time becomes now. Correct.
  - A commit plus `markOwed` landing between the level check and the `Update`: the fresh entry is removed (finding 1).
- `pushOwnerCommit`:
  - `!ahead`: settles, and only logs a ledger error. Correct.
  - Ahead: the entry is untouched. Correct.
  - `HasUnpushed` error: returned before the settle. Correct.
- Test row `TheBoardPushesAtOnceWhileTheClockMovesBetweenReads`, traced by hand:
  - On the old code every `nextDue` read sits 1ms past `now`, so it waits; after more than 3 waits the context is cancelled with 0 pushes, and the row fails.
  - On HEAD it pushes once with no wait.
  - Every other row leaves `tick` at zero.
  - Correct.

**Findings:**

1. **LOW, design** — `internal/boardengine/sync.go:44-60`, `settleOwedPush`
   - The level check (`HasUncommitted`, `HasUnpushed`, `Read`) runs outside the ledger lock, and the `Update` callback removes whatever entry stands under the lock without checking again.
   - Suppose a board write commits after `HasUnpushed` answered false, and its pusher's `markOwed` writes `FirstOwed` before this `Update`. The fresh owed entry is then deleted while the commit is unpushed.
   - A pusher already sitting in an interval wait (`awaitDue` → `waitForWake`) wakes on the removal but finds no `PushNow`, so it keeps waiting. Until its next attempt the hub reads as not owed while the board is ahead. `recordAttempt` (`run.go:636`, through `updateEntry`) then recreates the entry with no `FirstOwed`, and only the next `markOwed` restores it.
   - This contradicts the summary's claim that "a write that lands between the push and the check keeps the board owed". The check guards only a write that lands before the check.
   - Fix: re-check under the lock. In the `Update` callback, keep the entry when its `FirstOwed` is later than the time the level check started, or do the level check inside the callback.

2. **LOW, design** — `internal/boardengine/sync.go:35-38`, `Sync`
   - After a successful push, an error from `settleOwedPush` (an unreadable git state or an unwritable ledger) is returned as `Sync`'s error. So `lym board sync`, reached through `battencli/drive.go:395`, reports a failure although the board landed on origin.
   - `pushOwnerCommit` (`ownerset.go:269-274`) treats the same failure as log-only, on the reasoning that "a ledger that cannot be written leaves only a stale sync age".
   - Fix: log the settle error in `Sync` the same way, rather than failing a push that already landed.

3. **LOW, design** — `internal/fabricengine/coalesce.go:31`, `coalescePush`
   - `pauserecord.Admit` still runs before the bounded acquire. `Admit` calls `Network(op)`, which waits at the gate (`internal/pauserecord/hold.go:474-475`).
   - A pause placed after the board pusher's `readPauseHold` (`run.go`, `attemptPush`) and before `Admit` therefore holds the board pusher without bound. The goal asks that it "never waits unbounded on a lock or gate".
   - The window is the gap between those two reads. The summary justifies it as "the board pusher already stops before its push when one does", which leaves the race uncovered.
   - Fix: pass the board pusher's bound to the gate as well, or rule this race out explicitly in the summary.

I created no throwaway repository.

**Tool calls:**
1. Read `pushOwnerCommit`'s full body, `AcquireWriteLockWithin`, `signalLockWait` and `syncBoard`'s step: the context held only the diff hunks, not the full bodies.
2. Read `BoardDirName`/`HubScratchDir`, `pauserecord.Admit`, and where `Board.boardPath` is set: needed to check that `filepath.Dir(boardPath)` gives the hub path and to see how the gate blocks.
