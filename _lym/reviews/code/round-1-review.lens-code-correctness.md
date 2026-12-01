```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes by hand with one concrete input.

**Per-function list**

- `StartCapture` loop, child recorded on the first start → `startRecorded`, returns the pid. Correct.
- `StartCapture` loop, child exits before recording → `startExited`, returns `startFailure` with no end and no retry. Correct: the child is already gone.
- `StartCapture` loop, first miss with `endChildren` ok → logs, starts child 2. Second miss → error "on each of 2 starts". Correct.
- `StartCapture` loop, first miss with `endChildren` failing → error "and ending it failed", no fresh start. Correct.
- `StartCapture` loop, `startDetached` fails on start 2 → returns that error. Child 1 was already ended. Correct.
- `startDetached`:
  - breakaway refused without fallback → `ErrBreakawayRefused`. Correct.
  - breakaway refused with fallback, plain start fails → wrapped error. Correct.
- `awaitStart`, child still queued at window expiry → `queueWait` goes 1s, then 2s… up to 30s; no capture reads while queued; `child.exited` is still watched. Correct.
- `awaitStart`, child seen queued at one expiry and gone at the next → `RecordWait` restarts. Correct.
- `awaitStart`, child queued from t=1s to t=29s, `RecordWait`=30s → **wrong**: at t=30 the child is neither recorded nor queued and `queueWait`==0, so the result is `startMissed` and a healthy child is ended (F1).
- `awaitStart`, child exits while queued (`poll` is nil) → `startExited`. Correct.
- `queuedForSlot`:
  - empty `WaitDir` → false. Correct.
  - one malformed `wait-*.yaml` in the directory → **wrong**: `ReadWaits` errors for the whole directory, so the result is false even when the child's own record is valid (F3).
- `nextQueueWait`: 0 gives the base (or the injected base); 16s gives 30s; 30s gives 30s. Correct.
- `endChildren`, `RoleCapture` under the owner, caller excluded → **too wide**: it also ends a capture child that a concurrent start registered under the same owner (F4).
- `endChildren` after the miss, when the child records its start inside SIGTERM's grace → **wrong**: the child is killed mid-capture and a second capture is started; `recorded()` is not checked again after the end (F2).
- `gateStuckCause`:
  - Entries nil → gate-attempts. Correct.
  - `drift` failed → gate-parent. Correct.
  - `drift` passed and another entry failed → gate-attempts. Correct.
  - parentGates nil → gate-attempts. Correct.
- `mapOutcome` chair gate and `writerExit` seat gate → the cause comes from `gateStuckCause`. Correct.
- `ParentSettlesGates()` with no arguments → nil list, so gate-attempts. Correct.
- `decideDrive` gate-parent row:
  - blocked, gate-parent, `LymSettles` false → hand back.
  - blocked, gate-parent, `ArbiterFirst` → hand back.
  - build changed → hand-over comes first, then the fresh driver hands back.
  - All correct.
- `lymClassOf(gate-parent)` → "". `classOf` → `ClassRunQuestion`, which is present in the stopclass table, so `Settle` does not panic. Correct.
- `darnWriteEntry` → `ParentSettlesGates(gateDrift)`. `resolvePlainGateClosure` `case gateDrift` → unchanged behaviour. Correct.
- driftcli and loomcli `WaitDir` → both use `gateslot.WaitDir(location.AnchorPath())`, the same directory the child's `acquireSlot` writes to via `w.slots()`. Correct.

**Findings**

1. **MEDIUM · design** · `internal/driftengine/spawn.go` `awaitStart` (window case, around lines 220–231 of the new file)
   The queue is read only when the window expires. A child that queued for most of the window and left the queue just before expiry is still inside its slot, lock and `Check` work. It is read as `startMissed` and ended.
   - Evidence: the queue check sits only in `case <-window.C`, and the restart needs `queueWait > 0` (diff 006, lines 220–231).
   - The child records its start only after the slot, up to 2s of lock retry (`captureLockRetry`, cli.go:31) and `Check` (capture.go, `RunCapture`).
   - This contradicts the doc "the start window runs only while no gate wait record names the child" (spawn.go `StartCapture` doc; doc.go:57).

2. **LOW · design** · `spawn.go` `StartCapture` loop, after `endChildren`
   A child that records its start between the window's last `recorded()` check and the SIGTERM (`endGrace` 5s, `runproc/end.go`) is killed mid-capture. A fresh child then starts a second capture.
   `recorded()` is not checked again after the end, so a start that did succeed is treated as a miss.

3. **LOW · design** · `spawn.go` `queuedForSlot`
   `gateslot.ReadWaits` fails on the first unparseable record in the directory (`wait.go`, `ReadWaits` parse error). One stale or corrupt foreign wait file therefore hides a validly queued child. The child is ended at expiry.

4. **LOW · design** · `spawn.go` `endChildren`
   `runproc.EndRole(RunProcDir, Owner, RoleCapture, …)` ends every capture child registered under the worktree owner (`end.go`, `EndRole`).
   With two concurrent starts (`lym drift capture` and the Drift-Baseline row), one start's miss also kills the other start's child, which may be healthy and queued or holding the lock. `ProbeLock` at entry does not exclude a child that is queued without the lock.

Tool calls:
1. Grepped `checkMain` and read `runCaptureChild` in `internal/driftcli/cli.go`. My context lacked the capture child's steps before its slot and its precondition, which I needed to place the slot wait and the lock relative to the start record.

No throwaway repositories created.
