```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens over the changed code in `spawn.go`, `end.go`, `cli.go` and the added tests.

**Findings**

1. **MEDIUM**: `awaitStart`, `case req.queuedForSlot(child.pid, queueWait > 0)` in `spawn.go`.
   - The queue cap can be overshot by up to the queue wait ceiling of 30s. The cap is checked only after each full wait: `queuedFor += queueWait`, then `queuedFor >= req.QueueCap`. The next wait is never cut to what is left of the cap.
   - Example: the waits run 1, 2, 4, 8 and 16s, so `queuedFor` reaches 31s. With a cap of 40s, the next 30s wait runs and the call returns at 61s.
   - The PATTERN bullet now says the verb's wait ends at the caller's keep-warm cap, and the cap exists to keep the calling agent warm. The code does not hold that bound.
   - The loom park wait handles this with `min(w.pause, w.deadline.Sub(now))` (`internal/loomcli/parkwait.go:85`).
   - A fix would clamp the next wait to `QueueCap - queuedFor` when `QueueCap` is non-zero.
   - The added cap test uses a 10ms cap against 1ms base waits, so it cannot see this.

2. **LOW**: `queuedForSlot` log call, now run on every poll tick.
   - F2 made `awaitStart` call `queuedForSlot` on each `Poll` tick, 50ms in production. A persistently unparseable wait file from another waiter now logs one Warn per tick. A child that never queues but waits for its record gets about 600 Warns per 30s window.
   - The same call also globs and reads the wait directory every 50ms.
   - Logging once per distinct error, or demoting the poll-tick read's log, would avoid this.

3. **LOW**: wording of the F6 error text in `StartCapture`.
   - It reads "did not record its start within 30s, and recorded its start while it was ended". That is self-contradictory, and `startFailure`'s way forward then advises running capture again.
   - No wrong result follows from it.

**Walked through and found correct**
- `awaitStart` state transitions:
  - Poll-tick queue detection.
  - The restart branch when the child leaves the queue.
  - Recorded-first ordering.
  - `window.Reset` under go 1.26 timer semantics.
- `queuedForSlot(pid, previous)`: a read error keeps `previous`. This holds on the poll path (false) and the window path (`queueWait > 0`).
- `startQueued` handling in `StartCapture`: the child is not ended, and the pid comes back with `ErrChildQueued`.
- `startMainCapture`: it maps `ErrChildQueued` to a success result with state "queued", and no other caller reads the new error. The Drift-Baseline caller leaves `QueueCap` at zero and ignores the pid.
- `endChild(child.pid)`: it ends only that pid's record and its descendants.
- `runproc.end` predicate change:
  - `ends` now takes a `Record`, so the `spared` set covers other records of the same role.
  - All callers go through `endsEveryRoleBut`, `endsOnlyRole` and `endsOnlyPID`, which were updated.
  - `TestEnd` calls `endsEveryRoleBut(tt.spare)` and `endsOnlyRole(tt.role)`, which still compile and match.
- The `end` seam is now `func(int) error`. No test or caller outside `spawn_test.go` sets it.
- The new tests use no wall-clock waits. Each has a 10s failure-path deadline only.
- Red-checks: the transcript shows each added test failing under its break.
  - Cap: break removed the `QueueCap` check.
  - F7: broken so an unreadable record reads not queued.
  - F6: broken so the recorded-while-ended check never matches.
  - F8: the end-by-pid predicate returns true.
  - F9: the gate-parent class returns unnamed.
  - F10: `WaitDir` blanked.
  - F12: start-error wrap text changed.
  - `TestNextQueueWait`: the ceiling `min` removed.
  - Poll-tick detection and the restart branch were each broken separately; the queued-wait subtests failed under both.

No throwaway repositories created.

**Tool calls:** none. The context already held every file this lens needed.
