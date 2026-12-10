```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each diff change to the goal points of the decision record. Each change traces to a goal point, but the diff covers only part of each point.

**Decisions.** The record is a decision record alone, with empty Scope, Decisions and Acceptance sections and no `Added after Discussion` entries. Its Goal has two fix points:
- **G1:** find where the board pusher parks, reproduce it in a test, and fix it so it pushes owed commits at once and never waits without bound on a lock or gate. A bounded wait reports the push as owed and retries.
- **G2:** a push of the board by any path, `lym board sync` included, clears the board's owed record in the push ledger.

**Changes → decision**
- C1, `nextDue` takes the caller's `now` (`internal/runpusher/run.go:526`, `run.go:549-550`) → G1 (the fix).
- C2, the fake clock's `tick` field and the row `TheBoardPushesAtOnceWhileTheClockMovesBetweenReads` (`internal/runpusher/run_test.go:70-71`, `:148-151`, `:411-425`) → G1 (the test that reproduces it).
- C3, the bounded push-lock wait → G1 (no unbounded wait):
  - `Bolt.Sync` and `coalescePush` take a `lockWait` (`internal/fabricengine/bolt.go:157-165`, `coalesce.go:25-40`).
  - `syncBoard` and `PusherSync` pass it (`internal/boardengine/sync.go:61-73`, `:105`).
  - Two new fields carry it: `Config.PushLockWait` and `Board.pushLockWait` (`config.go:53-55`, `board.go:32-33`, `:69`).
  - Forced edits: the `fabriclayout/pushtypes.go:134` comment, `boardengine/doc.go:495-496` and the `sync.go` header.
  - The `PushLockWait` knob is forced by C4, which needs a short wait. It is not unrequested scope.
- C4, the scenario step `PusherSyncLeavesThePushOwedWhileThePushLockStaysHeld` (`sync_integration_test.go:252-275`) → G1, forced by C3.
- C5, `settleOwedPush`, called from `Sync` (`sync.go:34-59`) and from `pushOwnerCommit` (`ownerset.go:256`, `:269-274`) → G2. The `doc.go:499-500` lines are forced by it.
- C6, the scenario step `LevelBoardClearsItsOwedLedgerEntry` (`sync_integration_test.go:179-199`) → G2, forced by C5.

No change lacks a decision, and no commit carries a `Pattern-Departure:` trailer.

**Decision → changes**
- G1: C1, C2, C3 and C4. It is built only in part; see finding 2.
- G2: C5 and C6. It is built only in part; see finding 1.

**Findings**

1. **MEDIUM, scope, `internal/boardengine/sync.go:41-59`:** G2 says a board push by any path clears the owed record, but only `Sync` and `pushOwnerCommit` call `settleOwedPush`.
   - `BoardDirName` equals `BoltDirName` (`internal/fabriclayout/hubpaths.go:33`), so the Bolt checkout is the board's repository.
   - These paths push that same branch and never clear the board's ledger entry: the hub-wide config edit and reconcile (`internal/configcli/hubwide.go:176`, `:256`), the shortname record (`internal/fabriccli/shortname.go:55`), the config heal (`internal/fabriccli/fabric.go:726`) and the clone seed push (`internal/fabricengine/clone.go:880`).
   - After any of these pushes the sync age keeps counting from the stale `first_owed`, which is the symptom G2 names.
   - The change description says "A board push by any path ends the board's owed push", which overstates the diff.
   - Fix: clear the entry in `Bolt`'s push path, or at each of these sites, or narrow the claim and get a ruling.
2. **MEDIUM, scope, `internal/fabricengine/coalesce.go:35-36` and `internal/boardengine/sync.go:115`:** G1 says the board pusher never waits without bound on a lock or gate, but the diff bounds only `board.push.lock`.
   - `pauserecord.Admit` still runs, with no bound, before the bounded acquire (`coalesce.go:35`). It calls `Network(op)`; see `internal/pauserecord/hold.go:474-475`.
   - `commitDirty` takes the board write lock with a blocking `flock.AcquireWriteLock` (`sync.go:115`).
   - The push-round lock in `gitrepo` is untouched.
   - The change description's "Design decisions" waive all three, but that is the writer's own claim. No ruling and no `Added after Discussion` entry accepts the gap.
   - Fix: bound these waits as well, or defer the gap to the run's parent for a ruling.

**Tool calls**
- First call (grep): other `Bolt` push sites beside board sync, the lock call in `commitDirty`, and `pauserecord.Admit`. My context held only the boardengine push paths.
- Second call (grep and sed): `BoardDirName`, and the push sites in `configcli/hubwide.go`, `fabriccli/shortname.go` and `fabriccli/fabric.go`. I needed to confirm they push the board's own repository.

I created no throwaway repository.
