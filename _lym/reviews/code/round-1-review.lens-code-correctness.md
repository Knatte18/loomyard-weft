```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes, ran one concrete input through it, and report what goes wrong.

**What I traced**
- **`childDriving`, run not `runfsm.Running`** (for example parked): returns `false, nil`. Correct.
- **`childDriving`, child record missing** (`ChildFound=false`): returns `false, nil`, so the run keeps its probe passes. Correct.
- **`childDriving`, child running and driver-lock directory missing**: `lockHeld` stats the directory, gets ENOENT and returns `false, nil`, so the result is `false`. Correct.
- **`childDriving`, child running, lock held, no record names the run**: `runLockRecord` returns `named=false`, so the result is `true`. Correct.
- **`childDriving`, a record names the slug and the pair path**: returns `false`, which matches the key batten's `lockStep` reads (`childParentLock.Read` calls `runLockRecord` with the same slug and `WorktreePath`). Correct.
- **`childDriving`, a record whose file does not decode** (`entry.Err != ""`): it is skipped, so the run counts as driving. Batten's `Read` skips the same record, so the two agree. Correct.
- **`childDriving`, `store.List` fails with a ReadDir error other than ENOENT, on the lock or tickets directory**: the error goes up through `dobbyRunViews` ("read the run %s") and fails the whole listing, for every run. Before this diff the listing never read parent locks, and batten's `lockStep` treats the same failure as a once-per-episode Warn. This is finding 2.
- **Lock-probe collision with a starting Go driver**: `DriveVerb` takes its lock with `AcquireWriteLockWithin(…, lock.ProbeGrace)`, and `readRunWait` already probes this lock on every listing. No new risk.
- **`planPass`, `ChildDriving` with a probe tick only** (`rs.LastPassExit == StatusModified`): `changed=false`, so the result is `passNone`. Correct.
- **`planPass`, `ChildDriving` with `ChildWrite`, Start, Advanced or a batten write**: `changed=true`, so the result is `passContinue`. Correct.
- **`planPass`, `ChildDriving` with `FullPassOwed`, Lift or another producer**: the full-pass branch runs before the new check, so the result is `passFull`. Correct.
- **`planPass`, `ChildDriving` while owned elsewhere**: the `OwnedElsewhere` branch runs first and a probe gives `passFull`. Correct.
- **`planPass`, `ChildDriving` with `InFlight` or a held `DriverLockHeld`**: returns `passNone` early. Correct.
- **`drivePasses` busy arm** (`a || b || c && d` parses as `a || b || (c && d)`): a driving child sets `busy`. A run whose verdict waits (pause covers, held) but whose child drives now also sets `busy`, so the loop keeps waking at the probe interval. Each wake is an in-process listing with no process start. Not wrong.
- **Kept listing on a tick with no probe due**: a run that is not re-read carries its old `ChildDriving`, but with no probe tick and no change trigger `planPass` gives none anyway. Correct.
- **`triggerFor` `childSeen` when a write is consumed while no pass is given** (verdict waiting): if the child stays running under its driver, no pass is needed. If it leaves running, `ChildDriving` turns false and the next probe gives the pass. Correct.
- **`TestPlanPass` new rows**: the base state has `LastPassExit=exited` equal to `StatusModified`, so a probe alone has no batten write and the expected values hold. Correct.
- **`TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn`, "landing" row**: `Owner.Pair=pair.WorktreePath()` and `Slug=run.slug` match `runLockRecord`. Correct.

**Findings**

1. **MEDIUM, design. `internal/dobbyengine/passes.go:221`: skipped probe passes no longer refresh the batten-watched marker.**
   - The marker records which dobby process watches the run and whether notices reach the drivers' parent.
   - Each Run-Shed `Call` refreshes it first, through `refreshWatched` (`internal/battenshed/innerrun.go:1258`) and `markBattenWatched`/`noticesReachDriversParent`, which reads `runParentRecorded` (`internal/battencli/wire.go:826`, `internal/battencli/notices.go:43`).
   - Whether the parent orch strand is recorded can change while the child keeps running. Before this diff the marker followed that within one probe interval; now it only updates at the next status write.
   - The Go driver reads `Watched()` at every stop (`internal/sheddriver/drive.go:865`, `:1112`). So it decides its stop facts and hand-back from a marker that can be stale.

2. **LOW, design. `internal/battencli/dobbyreads.go` `childDriving`, the `runLockRecord` error return: one parent-lock read failure stops the dobby driving every run.**
   - Any `parentlock.Store.List` failure other than a missing directory, such as a permission or I/O error on the lock or tickets directory (`internal/parentlock/store.go:374`, `:224`), now fails `dobbyRunViews` for every run on every tick, so the dobby drives nothing.
   - The same failure inside batten is a once-per-episode Warn that changes nothing (`internal/battenshed/innerrun_parentlock.go`, `seamFailed(failLockRecordUnreadable, …)`).
   - A failed read could instead leave `ChildDriving` false with a Warn, which keeps the probe passes.

**Tool calls**
- `sheddriver.ReadDriveWait`, `DriveVerb` lock acquisition and `readRunWait`: to check whether the new driver-lock probe could collide with a starting driver; my context lacked how the driver takes its lock and whether the listing already probed it.
- `parentlock.Store.liveTickets`: to find the error sources of `List`; my context showed only `List` itself.

I created no throwaway repositories.
