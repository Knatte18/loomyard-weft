---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/sync.go#commitDirty
    summary: "The goal says the board pusher never waits unbounded on a lock or gate, but PusherSync still waits without bound on the board write lock in commitDirty, on pauserecord.Admit in coalescePush, and on the per-repository push-round lock; only board.push.lock is bounded."
    fix: "Defer to the run's parent with two choices. (a) Accept the gap: the change description's Design decisions argue each remaining wait is short in practice (write lock held for one board write, Admit waits only inside the window between readPauseHold and Admit, the round lock's holder runs one git push); the parent rules that this satisfies the goal. (b) Bound them: in internal/boardengine/sync.go commitDirty, take the write lock with lock.AcquireWriteLockWithin(lockPath, lockWait) when syncBoard's lockWait is not fabriclayout.LockWaitUnbounded (pass lockWait through syncBoard's step into commitDirty), and on a timeout return an error wrapping fabricengine.ErrPushLockBusy so fabricengine.IsPushOwed reads it as owed; for pauserecord.Admit and the gitrepo push-round lock, unverified: whether pauserecord offers a bounded admission and how gitrepo takes the round lock were not read, so (b) needs a bounded variant of each built first."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/boardengine/sync.go#settleOwedPush
    summary: "The goal says a push of the board by any path clears its owed ledger record, but other pushes of the same Bolt branch never clear it: the hub-wide config write and reconcile (internal/configcli/hubwide.go:176 and :256), the shortname record (internal/fabriccli/shortname.go:55) and the config heal (internal/fabriccli/fabric.go:726)."
    fix: "Export settleOwedPush from internal/boardengine (e.g. SettleOwedPush(boardPath string) error, building its own fabricengine.NewBolt) and call it after each successful bolt.Push in internal/configcli/hubwide.go (after line 176 and after the push at line 256), logging its error as pushOwnerCommit does. For internal/fabriccli/shortname.go:55 and internal/fabriccli/fabric.go:726, unverified: PATTERN-fabric-boundary says fabric learns nothing of the board, and whether fabriccli may import boardengine or pushledger's BoardKey was not settled; if it may not, leave those two sites and narrow the change description's \"A board push by any path ends the board's owed push\" and the boardengine/doc.go line to the paths that clear it. The clone seed push (internal/fabricengine/clone.go:880) runs on a hub with no ledger yet and needs no change."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/sync.go#settleOwedPush
    summary: "settleOwedPush checks the board is level outside the ledger lock and then removes whatever board entry stands under it, so an entry a pusher's markOwed writes for a commit made after the level check is deleted while that commit is unpushed; the summary's claim that such a write keeps the board owed holds only for a write before the check."
    fix: "In internal/boardengine/sync.go settleOwedPush, read the board entry with pushledger.Read before HasUncommitted and HasUnpushed, and in the pushledger.Update callback remove the entry only when the current entry's FirstOwed and LastAttempt equal the ones read; otherwise return cur, found, nil to keep it. Also reword the change description's Design decisions bullet to say the check covers a write that lands before it, and a running pusher re-marks a write that lands after it on its next pass."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/sync.go:35
    summary: "Sync returns settleOwedPush's error after a push that already landed, so lym board sync and batten's BoardSync seam (internal/battencli/drive.go:395) report a failure for a stale ledger entry, while pushOwnerCommit only logs the same failure."
    fix: "In internal/boardengine/sync.go Sync, call settleOwedPush after a successful syncBoard and on its error log logger.Warn(\"boardengine: the board's owed push stays in the push ledger\", \"path\", boardPath, \"error\", err) as pushOwnerCommit does, then return nil. Add the logger import if sync.go lacks it."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius names pusher, but the diff also changes lym board sync, batten's BoardSync and every pushed owner and claim write of the board, which now run the ledger clear."
    fix: "In _lym/landing/summary.md under ## Merge danger, change the line to **Blast radius:** board"
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/boardengine/sync_integration_test.go#stepSyncLevelBoardClearsItsOwedLedgerEntry
    summary: "The new scenario step makes its own write, commit and push only to assert the ledger clear, which the existing DirtyBoard_CommitsAndPushes step's Sync to level could hold."
    fix: "Move the ledger seed (the pushledger.Update writing Entry{FirstOwed, IntervalS: 60}) to the start of stepSyncDirtyBoardCommitsAndPushes before its Sync, and the pushledger.Read assertion that the entry is gone to its end; delete stepSyncLevelBoardClearsItsOwedLedgerEntry and its row in TestSync_Scenario's steps. Unverified: that the merged step still fails once settleOwedPush is removed from Sync."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-pair-remote.md:47
    summary: "The rule lists an unreachable origin and a held teardown lock as the owed pushes the pusher retries, and the diff adds a board push lock still held after the board pusher's bounded wait, which it does not name."
    fix: "In pattern/PATTERN-pair-remote.md line 47, change the sentence to: An owed push, on an unreachable origin, a held teardown lock or a push lock still held after its bounded wait, is retried in the pusher with no record and no notice."
---

### [MEDIUM] Waits other than the board push lock stay unbounded

**Location:** `internal/boardengine/sync.go#commitDirty`, `internal/fabricengine/coalesce.go:31`
**Issue:** The goal's fix line asks that the board pusher "never waits unbounded on a lock or gate".
The diff bounds `board.push.lock` only.
`commitDirty` still takes the board write lock with a blocking `AcquireWriteLock`.
`coalescePush` still calls `pauserecord.Admit`, which waits at the pause gate while a pause covers the process (`internal/pauserecord/hold.go:474`); a pause placed between `attemptPush`'s `readPauseHold` and `Admit` holds the pusher for the length of the pause.
The push-round lock is untouched.
The change description waives all three in its own Design decisions, which no ruling backs, so the parent decides.

### [MEDIUM] Other pushes of the board's branch leave its owed record

**Location:** `internal/boardengine/sync.go#settleOwedPush`
**Issue:** The Bolt checkout is the board's repository.
`configcli`'s hub-wide config write and reconcile, `fabriccli`'s shortname record and its config heal push that branch through `Bolt.Push` or `PushRecorded`, and none reaches `settleOwedPush`.
With no board pusher running to settle the level entry, the hub's sync age keeps counting from the stale `first_owed` after such a push, the symptom the goal's second bullet names.

### [LOW] The ledger clear can remove an entry written after its level check

**Location:** `internal/boardengine/sync.go#settleOwedPush`
**Issue:** `HasUncommitted`, `HasUnpushed` and `Read` run outside the ledger lock, and the `Update` callback removes the entry unconditionally.
A board write that commits after the level check, followed by its pusher's `markOwed`, loses its owed record until the pusher's next pass re-marks it.
The window is small and the running pusher heals it, so the cost is a sync age that briefly reads level.

### [LOW] Sync fails a landed push on a ledger error

**Location:** `internal/boardengine/sync.go:35`
**Issue:** After `syncBoard` pushed, an error from `settleOwedPush`, from git status reads or the ledger write, becomes `Sync`'s error.
`lym board sync` and batten's `BoardSync` re-step then report a failed sync for a board already on origin.
`pushOwnerCommit` treats the same failure as a warning, with the reason in its comment.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md#Merge danger`
**Issue:** The door `two-way` holds: the ledger is a local cache a pusher rebuilds, no record or board format changes, and nothing new is pushed outward.
The blast radius `pusher` misses that `boardengine.Sync` and `pushOwnerCommit`, the paths behind `lym board sync`, batten's board sync and every owner and claim write, now run ledger code and can return or log its errors.

### [LOW] The ledger-clear step duplicates the dirty-board step's push

**Location:** `internal/boardengine/sync_integration_test.go#stepSyncLevelBoardClearsItsOwedLedgerEntry`
**Issue:** `DirtyBoard_CommitsAndPushes` already drives a dirty board through `Sync` to level.
The new step repeats that write, commit and push in a tier-1 scenario only to add the ledger assertion, which the existing step can carry.

### [NIT] PATTERN-pair-remote's list of owed pushes misses the held push lock

**Location:** `pattern/PATTERN-pair-remote.md:47`
**Issue:** The board pusher now returns an owed failure wrapping `ErrPushLockBusy` when `board.push.lock` stays held past its bounded wait.
The rule's list of owed causes names neither this nor the pair pusher's existing bounded lock wait.

## Rejected

- Root cause (focus 1): kept, no finding. Before `c2456fba4`, `awaitDue` read the clock, then read the milestone file, and `nextDue` read the clock again for every branch that ends at `due = deps.Now()` or a `later` of it, so `now.Before(due)` held on every pass for the board, the landing target and a records target at its milestone or max age. `waitForWake` then returned on its sub-millisecond timer and the loop repeated, which leaves a ledger holding only `first_owed`. The record names no CPU figure for the live process, so whether a tight loop of timer, inotify and flock calls looks like the reported futex sleep cannot be settled from the code; the deterministic loop alone explains the observed ledger. The `Root-Cause:` trailer names that defect and sits on `c2456fba4` alone.
- Lost wrapping in `coalescePush` (focus 4): `acquirePushLock` wraps both lock errors as `fabricengine: acquire push lock: %w` (`internal/fabricengine/pushanchored.go:133`, `:141`), so the unbounded path returns the same message as before.
- Owed classification of the bounded wait (focus 3): `fabricengine.IsPushOwed` reads `ErrPushLockBusy` as owed (`pushanchored.go:51`), and runpusher's `Owed` seam uses it (`internal/runpusher/run.go:172`), so `recordAttempt` doubles the interval with no failed-push record or notice.
- `TestRun` fake clock (focus 2): only the new row sets `tick`, so every other row reads an unmoving clock as before; traced by hand, the new row waits four times and pushes nothing on the parent's `nextDue`, and pushes once with no wait on HEAD.
- Scenario ordering (focus 7): each step runs in its own `t.Run`, so the held lock's `t.Cleanup` releases it before the next step, and `BoardWrite_CommitsBoardJSONWithNoLockFile`'s `Sync` commits and pushes the leftover `tasks.json` before its assertions; the ledger step seeds its entry through `pushledger.Update` and asserts its absence after `Sync`.

## Focus departures

- "Test TheBoardPushesAtOnceWhileTheClockMovesBetweenReads ... confirm it fails on the parent commit and passes on HEAD": confirmed by tracing the row through the parent's and HEAD's `nextDue` by hand, not by running it. The review is read-only and runs no second checkout, and the verify gate already ran the test on HEAD.
