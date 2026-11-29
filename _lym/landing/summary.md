# loom start and resume wait for the driver to park, with --no-wait

`lym loom start` and `lym loom resume` refused with `driver_not_parked` whenever a run had halted but its driver had not parked yet, or a lock of the driver's post-run work was still held.
The driver parks within seconds, so every caller wrapped the verb in a retry loop of its own.
Both verbs now wait for the park themselves and then act.

## What changes

- **The wait.**
  Where `start` and `resume` refused with `driver_not_parked`, they now wait and try again:
  for a live driver over a halted run to write its park marker, for a Go driver's driver lock to be released,
  and, in `resume`, for a run lock held over a non-running run to be released.
  Once the driver parks or the lock is free, the verb acts as it would have on a first try: it wakes the parked driver or spawns a fresh one.
- **Its bound.**
  The wait wakes after one second, doubling to eight seconds, and ends at the keep-warm cap of the calling strand's role, read through `shuttleengines.KeepWarm`.
  A caller that is no strand, such as the operator's shell, gets the resolver's fallback cap.
  Past the cap the verb refuses with `driver_not_parked` and the same message as before, which names the retry.
- **`--no-wait`.**
  Both verbs take `--no-wait` (`shedrun.NoWaitFlag`), which keeps the immediate refusal.
- **A driver waiting out a network failure.**
  A Go driver that holds its driver lock and keeps a wait record (`sheddriver.ReadDriveWait`) is still driving the run, not about to park.
  Both verbs answer at once with a success envelope.
  Its `message` says the driver drives the run, and its `waiting` field holds the record.
  Nothing else changes, since the driver steps again once the wait ends.
- **Batten.**
  Batten starts its child with `lym loom start --no-wait`.
  `childSpawnError` still maps the refusal to `battenshed.ErrChildNotParked`, which the inner run retries on a later probe,
  so no batten or dobby tick blocks on the wait.

## Design decisions

- **The bootstrap lock is released while the verb waits.**
  Each attempt takes the bootstrap lock, and an attempt that finds the park pending gives it up before the pause.
  The `step` verb a Go driver runs takes that same lock.
  Holding it through the wait would stall a settling driver until the cap and then refuse anyway.
  `resume`'s attempt loop sits in its command.
  `start` gains `spawnOrAwaitPark`, which re-runs `runDriverSpawnAndWait` after each pause and releases the lock on every path out.
- **The refusal is the attempt's own.**
  `runDriverSpawnAndWait` and `resumeFromRunState` take a `*parkWaiter`.
  Where they would refuse with `driver_not_parked` while the waiter may still wait, they write nothing and report the park pending.
  The past-cap refusal is therefore the same refusal, at the same site, as before.
  A nil waiter, or a receiver whose park-wait seams are unset, waits not at all, so the existing refusal tests stand unchanged.
- **The cap is resolved lazily,** on the first attempt that finds the park pending.
  A call whose driver is parked or absent never loads the shuttle config to resolve it.
- **The answer to a waiting driver is a success, not a refusal.**
  The run is being driven, like the existing no-op success for a running run.
  Batten's `--no-wait` start therefore reads it as nothing to retry.
- **An unreadable wait record reads as none.**
  It is logged at Warn, and the verb goes on to the park wait, which ends in today's refusal at worst, so a corrupt record cannot wedge the verbs.
- **The run lock wait is `resume`'s alone.**
  `start` never refused a held run lock over a non-running run with `driver_not_parked`, so it gains no wait for one.
- **The wait is listed as a waiting loop** in `pattern/PATTERN-daemon-wakeups.md` and in the scanned file list of `cmd/lym/daemonwakeups_test.go`.

## Tests

`internal/loomcli/parkwait_test.go` holds two tier0 table tests over an injected clock.
Each pause of the clock advances it and changes the run as a parking or settling driver would.

- `TestResumeVerb_WaitsForThePark` pins that `resume` waits for a driver that parks, a run lock that is released and a Go driver lock that is released, and then wakes or spawns.
  It also pins that `resume` refuses with `driver_not_parked` naming the retry once the cap passes, refuses at once under `--no-wait`, and answers a driver with a wait record at once.
- `TestSpawnOrAwaitPark` pins the same for `start`, through its parked-driver resume and its spawn.

Both tests assert that every pause runs with the bootstrap lock released.
They also assert the pause sequence of a wait that reaches its cap: 1s, 2s, 4s, then the 3s left of a 10s cap.

## Merge danger

**Door:** two-way
**Blast radius:** loom
