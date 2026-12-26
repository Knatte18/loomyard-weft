---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/lock/oslock/oslock.go#AcquireWriteWithin
    summary: "The diff fixes two production bugs, the bounded lock acquire and the lost resync debt, and no commit of the range carries a `Root-Cause:` trailer for either"
    fix: "Put the trailers on the new commits this round's fixes make, never by amending. On the commit for F3 and F4 write `Root-Cause: a bounded lock acquire started its timeout before its first attempt, and TryLockContext makes no attempt under an ended context, so a free lock was reported as held`. On the commit for F5 write `Root-Cause: payOwed deleted a hub's resync debt after its write returned, so a debt made during that write was deleted unpaid`."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/farmroute_integration_linux_test.go:704
    summary: "The kept-off row's ExpectedSeconds was pinned to 1 and is now whatever the first record says, so a record with a wall time of 0 or a wildly wrong one passes; no `Loosened-Check:` trailer names a measured cause"
    fix: "In runFallbackCase, read `callStart := time.Now()` just before `end := exe.runGreenAware(run)` and `callWall := time.Since(callStart).Seconds()` just after it. In the `if tt.keptOff` branch that sets want.ExpectedSeconds, first add `if wall := records[0].WallSec; wall <= 0 || wall > callWall { t.Errorf(\"first attempt's wall time = %v s; want it above 0 and within the call's %v s\", wall, callWall) }`. That bounds the expectation by a time the test measures itself, on any machine load. Unverified: that the farm attempt's `started` (`granted` in farmattempt.go) is read from time.Now and not from the test's slotClock, so check its assignment first; and that the row still fails once the code it covers is broken."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: lymnet/internal/filelock/filelock.go#AcquireWithin
    summary: "The network module's own bounded acquire keeps the defect the diff fixes in oslock: it starts the timeout first, so an ended wait reports a free lock as held"
    fix: "In AcquireWithin, build `fl` first and call `locked, err := fl.TryLock()`; only when `err == nil && !locked` create the timeout context and call `_, err = fl.TryLockContext(ctx, retryDelay)`. Keep the DeadlineExceeded and error branches as they are. Add `A free lock is taken however short wait is.` to its doc comment. In filelock_test.go's TestLocksExcludeEachOther, after the `requireExclusive(true)` that follows `release(t, within)`, add an AcquireWithin(path, 0) that must return true and a nil error, and release it."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lock/lock.go#AcquireWriteLockWithin
    summary: "The wrapper nearly every caller uses does not state the new guarantee, which only oslock.AcquireWriteWithin documents"
    fix: "Add the line `// A free lock is acquired however short wait is.` as the last line of AcquireWriteLockWithin's doc comment."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/slackengine/holder_test.go:344
    summary: "blockFor now registers its release before r.start registers the holder's stop, so an early failure of the test runs stop first, waits out its 10 s bound and adds a false error"
    fix: "In the ABlockedHintWriterStallsNeitherTheAckNorThePing subtest, add `t.Cleanup(release)` on the line after `r.start(r.holder(r.a, dialer, writer))`, with the comment `// Cleanups run last first, and the holder cannot stop while a write is blocked.` above it. The release is guarded by sync.Once, so the second call does nothing."
---

The diff makes the change the board entry asks for.
Each fix addresses a cause that can be traced in the code, and the two production changes are correct on every path that was walked through.
The findings are one missing trailer, one weakened expectation and three small gaps.

I ran the changed tests through `lym gate test`, and all passed:

- **tier0, 10 repeats:** `slackengine`, `lock`, `gatecli`, `pairteardown` and `creelengine`, 710 passed.
- **tier0 and tier1, 3 repeats:** `gitexec`, `testmain`, `gatecli`, `battencli` and `lymnet/peerservice`, 273 passed.

These runs show that the tests pass; they do not reproduce the original failures.

### [MEDIUM] No commit names the root cause of the bugs it fixes

**Location:** `internal/lock/oslock/oslock.go#AcquireWriteWithin`, and `internal/slackengine/holder.go#payOwed`

**Issue:** The answer key is a decision record alone and asks to find and fix root causes.
The nine commits of the range carry no `Root-Cause:` trailer.
The messages of 53feb63a2 and d4bc12c8d explain the causes in prose, so only the trailer is missing.

### [MEDIUM] The lease expectation follows the record without checking it

**Location:** `internal/gatecli/farmroute_integration_linux_test.go:704`

**Issue:** The stated cause is right: the first attempt runs in real time, and `wholeSeconds` rounds its wall time up, so a run over one second asked for two.
The new expectation is computed from `records[0].WallSec`, which the code under test writes.
A record with no wall time now gives 0 on both sides and passes, where the old value of 1 failed.
Goal step 4 forbids loosening an assertion.

### [LOW] The network module's bounded acquire has the same defect

**Location:** `lymnet/internal/filelock/filelock.go#AcquireWithin`

**Issue:** It creates the timeout context before `TryLockContext`, which returns the context's error before any attempt once the context has ended.
Its callers are `lymnet/farmlisten/run.go:91`, which waits 250 ms, and `lymnet/farmserve/entry.go:133`.
Those waits make a hit unlikely, and no listed test traces to it, so this is LOW and not the MEDIUM the lens gave.

### [LOW] The lock wrapper does not state the new guarantee

**Location:** `internal/lock/lock.go#AcquireWriteLockWithin`

**Issue:** Callers outside `oslock` read this comment, and it does not say what a zero or expired wait does with a free lock.

### [LOW] An early failure of the blocked-writer test hides its cause

**Location:** `internal/slackengine/holder_test.go:344`

**Issue:** Cleanups run last first.
With the block now set before the start, `running.stop` runs before the release.
The upkeep goroutine is then still blocked in `write`, `Run` waits for it, and `stop` reports "the holder's Run did not return" after its bound.

## Focus questions

- **Lock callers:** no caller relies on a zero wait meaning "do not try", and a zero or negative wait on a held lock still reports it as held.
- **`payOwed`:** no resync is lost, and one upkeep goroutine runs at a time.
  A hub owed again after a read dropped it is dropped by the next read that stands.
- **Causes:** each stated cause is present in the code.
- **`buildClock`:** production leaves it nil and keeps its timing.
  The test's clock goroutine ends by itself within a minute.
- **Sibling patterns:** F3 is the one worth fixing here.

## Rejected

- `freePort` can still collide with another process that picks the same port: its comment promises only this process, and the range lies below Linux's default range for outgoing connections.
- `freeLoopbackPort` in `internal/farmlive` listens and closes as the old `freePort` did: its test is in none of the lists, so the board entry does not ask for it.
- `payOwed` could restore an older `Geometry` over a newer one after a failed write: both are keyed by the same hub path, and the next live-hub read drops an unlisted hub.
- `snapshotProcesses` skips a process whose command line reads empty: it is test support that also skips kernel threads this way, and the test's wait removes the race.
- The board entries T16 and T17 read as tasks and not notes: the board output does not show who promoted them, and they are not part of the diff.
