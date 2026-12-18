```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, running one concrete case through each.

**Function and branch list**

- `childDriving`, running child, Go driver lock held: it returns what `passWatchesNothing` returns, the same as before the diff. Correct.
- `childDriving`, driver lock free and run lock held (an llm step): reads driving, subject to `passWatchesNothing`. Correct as a reading, but the probe takes the lock; see F1.
- `childDriving`, both locks free, or either read fails: the error goes to the caller, which warns once and leaves the child not driving. Correct.
- `childDriving`, lock directory missing: `lockHeld` reads not held. Correct.
- `childHaltQuiet`, run not Halted or child record not found: returns false. Correct.
- `childHaltQuiet`, child is awaiting: Halted in runfsm, but `HaltQuiet` rejects the state and returns false. Correct.
- `childHaltQuiet`, `HaltQuiet` fails: the error goes to `unreadableChildHalt`, the halt reads not quiet and probe passes continue. Correct.
- `passWatchesNothing`: the code moved out of `childDriving` unchanged. Correct.
- `HaltQuiet`, no memory record or no scratch dir: `ReadJSON` treats ErrNotExist on the lock as absent and returns false. Correct.
- `HaltQuiet`, `OwnedBy` set or `OwnerDue`: false. Correct.
- `HaltQuiet`, re-step condition `Stop != key || !Off && !NextAt.After(now)`: `&&` binds tighter than `||`.
  - Halt pass at t0 with probe 2s: `NextAt` = t0+2s. Read at t0 gives quiet; read at t0+2s gives not quiet. Correct, and it matches the test's boundary rows.
  - A longer history changes `Stop`, so the halt reads not quiet. Correct.
- `HaltQuiet`, halt-warned marker missing: false. Another read error is returned. A history length that differs from the marker gives false. Correct.
- `HaltQuiet`, revived marker missing: false.
  - A malformed marker reads as found with result "", so the revive reads spent. That matches `reviveDeadDriver`, which treats such a marker as already tried. Correct.
- `HaltQuiet`, notices:
  - A failed revive also owes the driver-dead notice, and the key stamp is `Episode.Since`, the same value `noticeStep` uses.
  - A nil `Deliveries` map gives a zero value, so the notice reads not dropped.
  - An unreadable notice marker reads as none sent, so the halt reads not quiet.
  - Correct.
- `HaltQuiet`, Notify not wired (`notices` false) or no orch strand recorded: the state-changed notice is never sent or dropped, so the halt never reads quiet. This is safe and costs no correctness.
- `readReviveResult` and `reviveFailed`: same meaning as the old inline parse. Correct.
- `writeRevivedMarker`, `MkdirAll` or `WriteFile` fails: it warns. The marker stays absent, so the halt reads not quiet and the next pass retries. Correct.
- `reviveDeadDriver` with `ChildDriverNone`: it writes `none` only when no marker exists, so an `ok` or `failed` marker survives. Correct.
- `reviveDeadDriver`, strand dead with a `none` marker: it revives and overwrites the marker. Correct.
- `reviveDeadDriver`, strand dead with an `ok`, `failed` or malformed marker: it treats the episode as tried, as before. Correct.
- `reviveDeadDriver` from `awaitingStep` with no strand: it now writes `none`. Entering blocked from awaiting clears the halt-warned marker, so `warnHaltEpisode` removes the revived marker and the new halt starts fresh. Correct.
- `binaryRestep`, re-step unwired or a hand-back halt: it records `off` under the stop key every pass, even while another machine owns the run. `HaltQuiet` still checks `OwnedBy` first. Correct.
- `binaryRestep`, owned elsewhere with the re-step on: returns nil and leaves `restep` untouched, as before. Correct.
- `binaryRestep`, `off` recorded and then on under the same stop: the `|| p.restep.off` clause resets the watch. Correct.
- `binaryRestep`, `DriverStrand` read fails after `nextAt` advanced: `HaltQuiet` reads quiet until `nextAt`, the same time the pass would retry. Correct.
- `applyMemory` and `saveMemory` carry `Off`, and an old record without the key decodes it as false. Correct.
- `planPass` with `ChildHaltQuiet`:
  - Probe tick only: none.
  - A child write, a batten write, Start, Lift or Advanced: continue, or full when one is owed.
  - Producer other than Run-Shed: full.
  - Correct.
- `drivePasses`, busy flag: a quiet halt keeps the loop waking at the probe interval, so the reading is taken again each tick and turns due. Correct.

**Findings**

1. **LOW · design · `internal/battencli/dobbyreads.go:537` (`childDriving`)**
   - **Summary:** The new run-lock reading probes by taking the lock, which can refuse an llm driver's step that starts at the same moment.
   - **Evidence:**
     - `lockHeld` (`dobbyreads.go:688`) calls `lock.TryAcquireWriteLock` and then releases.
     - `shedengine.Step` takes the same run lock with `TryAcquireWriteLock` and no `lock.ProbeGrace` wait (`internal/shedengine/run.go:605-611`). It refuses with `ErrShedBusy`, which `loomAfterStep` reports as a busy refusal (`internal/loomcli/halt.go:162-170`).
   - **Frequency:** The probe now runs on every dobby listing for each running child whose Go driver lock is free, which is every llm-driven child. Before the diff, the listing probed only the driver lock, and the Go driver waits `ProbeGrace` for that lock.
   - **Why LOW:** The window is one flock and release, and a run-lock probe already exists through `ChildDriverLocked` (`dobbynotice.go:216`, used from `beamcli/dobbydeps.go:884`). This change raises how often the collision can happen; it does not create it.
   - **Fix:** Have `Step` and `Run` wait `lock.ProbeGrace` for the run lock, which is the repository's own answer to probe contention (`lock.go:13-16`). Otherwise, accept the risk and say so.

2. **LOW · design · `internal/battenshed/innerrun_haltquiet.go:473-476` (`HaltQuiet`)**
   - **Summary:** A `none` marker reads as a spent revive even after a driver strand appears later in the same halt, so the revive that strand's death needs is delayed until a status write or the next due re-step.
   - **Evidence:**
     - `reviveDeadDriver` still revives a dead strand found after a `none` marker (`innerrun.go` `found && result != reviveResultNone`).
     - `HaltQuiet` counts any found marker as spent (`tried`), so the dobby gives no probe pass to reach that revive.
     - For a hand-back halt, the re-step is off, so no probe tick ever turns the reading due.
   - **Conflict with the summary:** It says a halted child whose driver strand is live keeps its probe passes so its death is caught. With a `none` marker written earlier in the halt, that does not hold.
   - **Fix:** Have `HaltQuiet` read a `none` result as spent only while the strand cannot have appeared since. Otherwise, narrow the summary's claim and accept the delay.

Tool calls:
1. `state.ReadJSON` and `ErrShedBusy` users: needed to know how a missing scratch dir reads, and who refuses on a held run lock. The manifest held neither.
2. `loomcli/halt.go`, `shedverbs/spec.go` and the `dobbynotice` `ChildDriverLocked` span: needed to see how a step's busy refusal reaches the llm driver.
3. Grep for callers of `ChildDriverLocked`: needed to tell whether a run-lock probe already ran in the dobby, which sets F1's severity.

No throwaway repository was created.
