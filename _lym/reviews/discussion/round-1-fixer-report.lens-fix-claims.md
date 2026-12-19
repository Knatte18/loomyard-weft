```yaml
lens: fix-claims
outcome: reported
```

I checked the claims that the fix added or rewrote against the code at HEAD. Two do not hold.

**Findings**

1. **MEDIUM.** Changed text: D9, "Such a step sets the fresh-start wait below its hold, so a start misread as fresh refuses and the step fails."
   This is false for the record-rewrite step. In that step the expected outcome is already a refusal with no notice, which is exactly what a start misread as fresh produces, so the step would pass.
   Evidence: `internal/dobbyengine/loop.go:406-411` refuses with `ErrDobbyRunning` and calls `postRefusedReexec` only `if reexec`. A misread fresh start therefore returns `ErrDobbyRunning` and posts nothing. The rewrite step today (`loop_test.go:439-460`) holds the lock for the whole test through `holdLoopLock` and expects `ErrDobbyRunning` with no notices. The claim holds only for the two steps where the lock is released, `loop_test.go:462-479` and `:517-532`, which expect a successful Run.

2. **MEDIUM.** Changed text: the D9 acceptance criterion, "no test in `internal/dobbyengine` sets a lock wait, or holds a lock, longer than 500 ms".
   The tests as designed cannot meet this bound. A refusal step needs another holder to keep the lock for the whole wait and the whole Run. Today that holder is `holdLoopLock`, which takes the lock with `TryAcquireWriteLock` and holds it until test cleanup, with no time bound. Other kept tests also hold the dobby lock outside the loop flow, and the cut does not touch them.
   Evidence: `loop_test.go:708-715` (`holdLoopLock`); `logfile_test.go:117` and `start_test.go:362`, `:375` (`lock.TryAcquireWriteLock`).
   Read literally, every refusal step breaks the criterion. It needs to bound only the waits set and the timed holds before a release or rewrite, not a lock held through a refusal.

These claims hold:
- `ReexecLockWait`'s zero waits ten seconds: `loop.go:318` `reexecLockWait = 10 * time.Second`, used at `loop.go:394-396`.
- The suppress branch of `postRefusedReexec`: `loop.go:735`, a notice only when the record's pid is still this process.
- `beamcli/dobbydeps.go` is the one production builder of `dobbyengine.Deps`, `beamHub` calls `copyRegistered`, and the empty-object table makes one in-loop `copyRegistered` call.
- A `calls` entry has no filter field.
- No hook marks the start of the wait: `AcquireWriteLockWithin` calls `oslock.AcquireWriteWithin` directly (`lock.go:41-45`).
- The test-growth-guard wording matches the board entry's text.

Throwaway repositories created: none.

Tool calls:
- Grepped `loop.go` for the `reexecLockWait` constant and the `postRefusedReexec` body, the lock waits and holds in dobbyengine's test files, and `AcquireWriteLockWithin` in `lock.go`. My context held only the call sites, not these bodies or the other test files.
- Ran `lym board get test-growth-guard` to read the entry's status; my context had its body but not its status. The query returned nulls, so this call gave nothing.
