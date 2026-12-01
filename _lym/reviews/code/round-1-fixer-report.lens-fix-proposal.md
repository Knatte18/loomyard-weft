```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1, F2, F4–F8, F10 and the others), looking for a concrete case where each is wrong.

**Findings**

1. **MEDIUM — F1: the queued return invites a duplicate child.**
   - Changed text: `startMainCapture`'s `ErrChildQueued` branch in `internal/driftcli/cli.go`, together with the `way_forward` text it returns. `StartCapture`'s entry guard is `ProbeLock` on `CaptureLock`.
   - Case:
     - A capture child that is queued for a gate slot takes the capture lock only after it gets the slot, so the lock reads free.
     - The verb now returns ok with `state: queued` after the keep-warm cap, and leaves the child running.
     - If the orch calls `lym drift capture` again, `ProbeLock` finds no held lock and `StartCapture` spawns a second child.
     - Two children then queue for the same capture.
   - Why it is worse now: F8's pid-only end means a later miss no longer ends the sibling child, so nothing ends the duplicate.
   - Evidence: review F8's own text ("`ProbeLock` at entry does not exclude another start's child that is queued without the lock"), and the `ProbeLock`-only guard at the top of `StartCapture`.
   - Fix: at entry, also refuse while `queuedForSlot` reads a capture child's wait record (or a live `RoleCapture` record exists) for this owner.
   - Fix: otherwise, say in the `way_forward` text that the verb must not be re-run while the child is queued.

2. **LOW — F7: a persistent corrupt wait file stops a stalled child from ever being ended.**
   - Changed text: `queuedForSlot(pid, previous)` returns `previous` on a read error.
   - Case:
     - The child is seen queued, then leaves the queue.
     - It stalls in its lock retry or `Check` without exiting or recording.
     - A stale corrupt `wait-*.yaml` from another waiter stays in the shared `WaitDir`.
     - Every check then returns `previous = true`, so the child never reads as having left the queue and is never ended at expiry.
   - Impact: the Drift-Baseline row leaves `QueueCap` zero, so its wait is unbounded and the driver hangs on it.
   - Evidence: `awaitStart`'s `case req.queuedForSlot(child.pid, queueWait > 0)` and `QueueCap` left zero in `captureSpawnRequest`.
   - Fix: bound the number of consecutive error reads that keep `previous`, or fall back to false after a few.

3. **LOW — F2 and F7 together: log spam from a corrupt wait file.**
   - Changed text: the poll-tick `req.queuedForSlot(child.pid, false)` call in `awaitStart`, combined with the unconditional `logger.Warn` in `queuedForSlot`.
   - Case:
     - The poll tick runs every `Poll` (50ms in production) for as long as `queueWait == 0`.
     - A persistent corrupt wait file makes each tick log a Warn.
     - That is up to about 600 Warn lines per 30s window, per start.
     - The tick also redoes a `Glob`, file reads and `proc.IsAlive` each time.
   - Fix: log once per `awaitStart`, or at Debug on the poll path.

I found nothing wrong with F4, F5, F6, F8's runproc change, F9 or F10 as proposed.

**Tool calls:** none. My context already held everything the lens needed.

**Throwaway repositories:** none created.
