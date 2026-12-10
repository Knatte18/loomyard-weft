```yaml
lens: code-tests
outcome: reported
```

Reviewed the diff's tests through the code-tests lens. Every critical behaviour has a test that pins it; the only finding is one LOW.

**Critical behaviours and the tests that pin them**

1. **An attempt due at once is due at the caller's clock read** (`nextDue` now takes `now`), so the board pusher pushes.
   - Pinned by `internal/runpusher/run_test.go` `TestRun` row `TheBoardPushesAtOnceWhileTheClockMovesBetweenReads` (around lines 411-425).
   - On the parent commit the second clock read lies past the first on every pass. The pusher waits each time, `onWait` cancels after 4 waits and pushes stay 0, so the row fails.
   - On HEAD it pushes once with no wait. The row's `wantWaits` is nil, and the check at run_test.go:550 then requires `f.waits` to be empty.
   - `tick` defaults to zero. No other row sets it (the grep finds only line 418), so the other rows' timings are unchanged.
   - The records target's milestone and max-age branches get the same fix on the same `due = now` line, and the row pins that line.
2. **The board pusher's push-lock wait is bounded**, and a held lock is an owed failure wrapping `ErrPushLockBusy`.
   - Pinned by `internal/boardengine/sync_integration_test.go` step `PusherSyncLeavesThePushOwedWhileThePushLockStaysHeld` (lines 252-275).
   - It asserts `errors.Is(err, ErrPushLockBusy)`, `IsPushOwed(err)`, and that the remote did not move.
   - On the old code the call would block for as long as the lock is held.
   - The held lock is released by the subtest's own `t.Cleanup`, since each step is a `t.Run` subtest (line 112). The next step's unbounded `Sync` therefore does not hang. The `tasks.json` left uncommitted is committed by that step's `Sync`, so `BoardWrite_CommitsBoardJSONWithNoLockFile` still checks what its name says.
3. **`lym board sync` still waits for the push lock without bound** (`LockWaitUnbounded`). Pinned by the existing step `ConcurrentCallSerializesOnBoardPushLock` (sync_integration_test.go:225-250). It asserts `Sync` blocks while the lock is held and succeeds once it is released.
4. **A `Sync` that leaves the board level removes the board's ledger entry.** Pinned by step `LevelBoardClearsItsOwedLedgerEntry` (sync_integration_test.go:179-199), which fails without the fix because the seeded entry would remain.
5. **A pushed write (`pushOwnerCommit`) clears the ledger entry: no test.** No finding: a missed clear leaves only a stale sync age. That is a status display, not lost code, lost data or a corrupted record.
6. **`settleOwedPush` keeps the entry while the board is ahead or has uncommitted changes: no test.** No finding: if this guard broke, the owed mark would drop until the running pusher writes it again on its next pass (`markOwed`). No code or data is lost.

**Findings**

- **LOW, design.** `internal/boardengine/sync_integration_test.go:179` (`stepSyncLevelBoardClearsItsOwedLedgerEntry`).
  - The new step adds its own file write, commit and push to origin only to assert that the ledger entry is removed.
  - The existing step `DirtyBoard_CommitsAndPushes` already runs a dirty-board `Sync` that pushes to level.
  - Seeding the ledger entry before that step's `Sync` and asserting the removal after it would cover the same behaviour without the extra commit and push.
  - Evidence: sync_integration_test.go:103-104 (step list) and 179-199.

**Tool calls**
- Read the `wantWaits` comparison in run_test.go and the bodies of `ConcurrentCallSerializesOnBoardPushLock` and `BoardWrite_CommitsBoardJSONWithNoLockFile`. My context lacked how TestRun compares waits for a row with nil `wantWaits`, and those two step bodies.
- Read sync_integration_test.go:108-118. My context lacked whether the steps run as `t.Run` subtests, which decides when the held lock's `t.Cleanup` runs.

I created no throwaway repositories.
