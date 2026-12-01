```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness — each function/branch, the case run, correct or not.

- `ChooseMachine` with `p.Farm == nil` → `Choice{Machine: MachineLocal}` before any history read — correct.
- `pickMachine`: Waiting=None, local 30 s / farm 30 s → farm — correct; Waiting=Local, 100/90 → farm (90 ≤ 100·0.9) — correct; 0/0 → no move (`other &lt; current` false) — correct.
- `slotQueue.take`/`startOf`: 2 slots, one holder of 1 slot freeing at 120 s, request of 2 → start 120 s; count 0 → every slot — correct.
- `holdUntilLastEnd` with no holders → `max(0,0)=0`, hold blocks nothing (matches "until the last active run's end") — correct; with one holder ending 20 s on 2 slots → both 20 s — correct.
- `localWait`: holder on slot 2 with Slots=1 → skipped — correct; holder with empty Tier → frees now — correct as designed; own ticket skipped by PID (Waiter.PID stamped by `prepare` before `waiterOf`, pool.go:263) — correct; lower-priority waiter skipped — correct.
- `farmWait`: holder with ExpectedSeconds 0 → frees now (consistent with a no-history local holder); own queued request skipped by worktree+tier — correct; priority compared on the same int scale on both machines — correct.
- `newRunHistory`/`hostFigure`/`expected`: 2 records of the key + 2 of another key → median of all 4 — correct; nothing on host → other host's figure; nothing anywhere → 0 both, tie — correct; empty Host record → caller; `machinename.Name()` failure → Host "" and records map to "" — correct.
- `latest` walks newest-first; `ReadRunRecords` returns file-name order, the name stamped at write — correct.
- `placeTier`: `leaser.Farm()` failing at start → cause, run takes local slots as before — correct. Grant arrives → receive from `done`, wait record removed, goroutine ended — correct. Tick with farm down while waiting on farm → `weighMachines` answers local; `endWait` cancels and drains `done`; move line names farm as down; local wait starts — correct. Farm request fails by itself first → `placed` returns cause → fallback `runWithSlots` — correct. Call cancelled → goroutine returns error, `placed` answers code 1 — correct. `current` never nil at `select` (weighed false only while current ≠ nil) — correct. Every return path follows a receive from `done`, so no goroutine leak; ticker stopped by defer — correct.
- `endWait` racing a grant: local — `AcquireSlots` returns lease or ctx error; a lease is kept — correct. Farm — if the answer arrives concurrently with cancel, `RequestFarmLease`'s `stop()` returns false and the connection is closed, so the grant is released at the farm, not leaked — correct.
- `weighMachines`: pool unreadable before waiting → farm with FarmRunTime 0 — acceptable; unreadable while waiting → stay — correct.
- `placed`: grant / cancelled / farm err / local err ordering — correct for production leasers.
- `runGreenAware` local grant → `held` passed to `runWithSlots`, which skips copies/inherited (already excluded by `farmRoute`); wait start kept from before placement — correct. Halt code → returns halt before printing fallback line — equals old cancel outcome — correct.
- `queueTicket` YAML write failure → `dropTicket` removes (absent) yaml, lock file, releases lock; error returned — correct.
- `dropTicket` removes yaml, then lock file, then releases; a `Waiters` probe in between finds yaml gone → skipped — correct.
- `heldTickets`/`outranked`: the prober's own ticket probes as held (flock conflicts across open file descriptions), rank == own priority → not outranked — correct.
- `heldTickets` vs ticket creation race — **not correct, see finding 1**.
- `Waiters`: held ticket with no yaml yet → skipped — correct; unparseable yaml → error returned, chooser keeps the run where it is — correct.
- `longWait`/`callHost`: call whose build record has no host and tiers on the farm → counts toward the farm — correct; split call → skipped — correct; no-verdict attempts filtered before grouping — correct; each host's slice re-sliced locally (not the map) — correct.
- `listenerLeaser.Farm` with nil `Queue` → slot count with nothing held — correct.

**Findings**

1. LOW — design — `internal/gateslot/priority.go` (`heldTickets` / `queueTicket`): ticket creation now races every probe. `queueTicket` takes its ticket through `lock.TryAcquireWriteLock`, which is gofrs `flock`'s `try`: it opens the file with `O_CREATE` and only then calls `flock` (flock `flock_unix.go:142-151`). Between those two calls a prober in `heldTickets` can list the file and flock it; the creator then gets `!acquired`, `queueTicket` fails with "is locked by another holder", and the acquire returns that error, failing the run with "cannot acquire a gate slot" (`priority.go:119-120`). Before the diff only a lower-priority acquirer probed, and only tickets ranked above its own, while PriorityOther made no ticket; now every waiter probes every ticket each poll, rank 0 included, and each waiting chooser probes all of them once a second (`priority.go:829-842`, `farmchoice.go` `localQueue`). The window is microseconds, so it is rare, but it fails a gate call.

2. LOW — design — `internal/gateslot/chooser.go:191` (`farmWait`): the run's own farm request is identified by `queued.Worktree == p.Worktree &amp;&amp; queued.Tier == p.Tier`, so another gate call in the same worktree waiting on the same tier (e.g. a second call beside a detached runner) is never counted as ahead. Its own local tickets are distinguished by PID, which has no such gap. Evidence: `chooser.go:191`; `farmwire.LeaseRequest` carries no PID or call id (`farmchoice.go:169-171`).

No other function or branch produced a wrong result, swallowed error or inconsistent state on the cases run.

Tool calls:
1. Read gofrs `flock` `try`/`setFh` and `AcquireSlots`' preamble in `pool.go:200-222` — the manifest did not show whether `TryLock` opens before it flocks, or whether the multi-slot path stamps the PID through `prepare`.
