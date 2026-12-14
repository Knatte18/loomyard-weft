```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness self-check of the fixer's change set for round-1.

**1. MEDIUM: `replaceFarmListener` (`internal/gatecli/farm.go`, F7) can now wait on an active run.**
- The start lock is now taken before the record is read, so `replace-listener` queues behind any holder of that lock.
- `startFarmListener` holds it across `awaitListenerDrain`, which has no bound, when the live listener has active runs and another address, token or forward.
- Case: `lym gate farm pair --listen <new host>` during a farm run is waiting, and a deploy runs `replace-listener`. It now blocks until the run ends, and the deploy's `startListeners` blocks with it. Before the fix it read `ActiveRuns > 0` and answered `leave` at once.
- This contradicts the command's own help, "It never waits on an active run."
- The review's rejection of the lock-wait concern assumed the record was read and the leave decided before touching the lock. The fix removed that order.
- A way out: take the lock without waiting indefinitely (`lock.AcquireWriteLockWithin`), or read the record and decide `leave` before locking, then re-read under the lock before ending or starting.

**2. LOW: `treeHashesTo` (`internal/lymrelease/holds.go`, F1) still reads Claude Code's markers before dropping them.**
- `DiskTree` lists `.in_use/<pid>` and then stats and hashes each one. The filter runs only afterwards.
- A session that ends between the listing and `entry.Info()` or the open makes `DiskTree` return an error wrapping `fs.ErrNotExist`.
- `treeHashesTo` turns that into `false, nil`, so a correctly installed release is judged not held and is installed again. The same applies to the post-install check at `install.go:210`.
- The window is small. Skipping `.in_use` during the walk closes it.

**3. LOW: the F11 test change (`internal/farmlisten/release_test.go`, commit `18518e1aa`) dropped the only assertion in that row that an abandoned fetch removes its spool.**
- The row now passes even if `releaseFetch.discard` never calls `os.RemoveAll`.
- The review asked for the removal, but the commit carries no `Loosened-Check:` trailer, which the fixer's instructions require for a removed assertion. A later commit can add it.

Nothing else found in F2–F6, F8–F10, F12 or F13.

Extra tool calls: one (a `grep` plus a `sed` span). It read the callers of `DiskTree` and `treeHashesTo` in `install.go`, and `ensureFarmListener` in `farmroute.go`, neither of which was in my context. I created no throwaway repository.
