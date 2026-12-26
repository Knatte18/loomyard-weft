```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each changed function and branch with concrete inputs. I read the code and ran no tests.

**List: function or branch, case run, result**

Production code
- `AcquireWriteWithin`, `internal/lock/oslock/oslock.go:137`
  - Free lock with wait 0: `TryLock` returns true, no context is made, and the lock comes back with its holder record. Correct.
  - Held lock with wait 0 or negative: `TryLock` returns false, the context has already ended, and `TryLockContext` gives `DeadlineExceeded`, so `(nil, false, nil)`. Correct.
  - Held, then released inside the wait: the retry loop takes it. Correct.
  - Missing directory: the `TryLock` error skips the wait branch and is returned wrapped with `%w`. Correct.
- `payOwed`, `internal/slackengine/holder.go:528`
  - Nothing owed: no targets, no write. Correct.
  - The write succeeds and a new debt is made during it: the new entry survives for the next upkeep. Correct.
  - The write fails: the notice is mailed and the hub is owed again. Correct.
  - The write fails and a new debt is made meanwhile: both use the same hub key, so one debt remains. Correct.
  - The write fails after `readLive` dropped the hub: the hub is owed again, and the next successful `readLive` drops it (`holder.go:472`). Correct.
  - Context ended between two targets: returns before the delete, so the rest stay owed. Correct.
  - Overlapping runs: `upkeepRunning` allows only one upkeep goroutine. Correct.
- `attemptBuild`, `internal/gatecli/build.go:122`
  - `buildClock` nil: `elapsedSinceNow()` and `time.After`, evaluated at the same point as before. Correct.
  - `buildClock` set: a fresh clock for each attempt, a rerun included. Correct.

Tests
- `clockOnceCounted`, `internal/gatecli/tierrun_test.go:96`
  - Run counted: a one-minute bound takes six waits of 10 s. Each adds exactly its wait before it fires, so no step is clipped, and the cause is `errTimeoutMinPassed`. Correct.
  - Count file absent or empty: the clock stands still. Correct.
  - Never counted: the poll goroutine ends after a minute. Correct.
- `runFallbackCase` lease expectation, `farmroute_integration_linux_test.go:700`
  - Kept-off row: `records[0]` is the first farm attempt. It is the only record in the history, so the median is its own wall time.
  - `FarmRunTime` is not scaled by the local overrun, so `math.Ceil` matches `wholeSeconds`. Correct.
  - Other rows expect 0; `noFarm` rows are skipped as before. Correct.
- Creel idle hook, `deliver_test.go:1229`
  - The hook runs without the fake's lock held, and later calls pass through the closed channel. Correct.
  - Early `Fatalf`: the release is registered after `start`, so it runs before `scheduler.Stop`. Correct.
- Git deadline check, `gitexec_unix_test.go:392`: missing file, empty file and `run\n` give false, false and true. Correct.
- Snapshot wait, `snapshot_linux_test.go:19`: empty command line keeps polling, the exact command line passes, and a child that never shows it is a fatal error. Correct.
- `freePort` and `listensOnEveryMachine`, `discovery_test.go:88`
  - Port already tried or busy on one address: skipped, and the listeners opened so far are closed. Correct.
  - No free port found: fatal error. Correct.
- `hintWriter.write`, `holder_test.go:48`: not blocked, blocked, and failing are each correct.
- `TestSocketHolder/ABlockedHintWriterStallsNeitherTheAckNorThePing`: the passing path is correct. The early-failure path is not; see finding 1.
- New row in `TestAcquireWriteLockWithin` with wait 0 on a free lock: acquired and released. Correct.

**Findings**

1. **LOW, `consistency`, `internal/slackengine/holder_test.go:344`:** moving `blockFor` above `r.start` reverses the cleanup order, so an early failure of this test stalls and reports a second, false error.
   - `blockFor` registers its release with `t.Cleanup`, and `start` then registers `running.stop`. Cleanups run last-in first-out, so `stop` now runs first.
   - If any `Fatalf` fires before the explicit `release()`, the upkeep goroutine is still blocked in `write`. `Run` cannot return because of `defer h.wg.Wait()`.
   - `stop` therefore waits its full 10 s and adds "the holder's Run did not return", which hides the real failure. Before the diff, the release ran first.
   - Evidence: `holder_test.go:75-87` (`blockFor`), `holder_test.go` `start` and `stop`, `holder.go:111`, `rig_test.go:43` (`awaitTimeout` is 10 s).
   - Fix: register the release once more with `t.Cleanup(release)` after `r.start(...)`. It is guarded by `sync.Once`, so a repeat call is harmless.

No wrong result, swallowed error or inconsistent failure state was found in the production changes.

**Tool calls (1)**
- One shell read, for three things my context lacked:
  - `ChooseMachine` and the overrun scaling in `internal/gateslot/chooser.go`, to check whether the farm's expected run time is scaled.
  - `awaitTimeout` in `internal/slackengine/rig_test.go`.
  - `env.start` and the cleanup registrations in `internal/creelengine`, to check cleanup order.

No throwaway repository was created.
