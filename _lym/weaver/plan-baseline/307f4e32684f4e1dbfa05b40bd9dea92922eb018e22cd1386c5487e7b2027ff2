# Card 3 — shared-file-locks

**Create:**
- `plan:lymnet/internal/filelock#ProbeGrace` -> `const ProbeGrace = 250 * time.Millisecond`
- `plan:lymnet/internal/filelock#TryAcquireShared` -> `func TryAcquireShared(path string) (*Lock, bool, error)`
- `plan:lymnet/internal/filelock#AcquireWithin` -> `func AcquireWithin(path string, wait time.Duration) (*Lock, bool, error)`

**Edit:**
- `lymnet/internal/filelock_test#TestLocksExcludeEachOther`

**Uses:**
- `internal/lock#AcquireWriteLockWithin`
- `internal/lock#TryAcquireReadLock`

**Intent:** Complete the module's lock owner for the listener, which probes its lock shared and takes it within a grace.

- `TryAcquireShared` takes a shared lock without blocking; it reports false with a nil lock and no error while an exclusive holder has it.
- `AcquireWithin` tries for the exclusive lock until `wait` has passed, then reports false with no error.
  A probe that holds the lock for a moment so does not turn a start away.
- `ProbeGrace` is that wait, the 250 milliseconds `internal/lock` uses.

`TestLocksExcludeEachOther` (tier0) gains assertions on the locks it already takes:
a shared try fails beside an exclusive holder and succeeds beside a shared one,
and `AcquireWithin` reports false beside a holder that stays and true once the test released it from another goroutine.
The failing case waits a few milliseconds and the succeeding one up to a minute, which it never reaches, since the release ends the wait.
So no loaded machine fails it, and the tier0 run grows by under 0.1 seconds.

**ImpactSummary:** Additive to one internal package of the module; no caller changes.
