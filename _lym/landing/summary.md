# Batten adopts an inner driver that takes its lock after the spawn's wait

## What changed

`lym loom start` waits up to 30 seconds for the Go driver it spawned to take its driver lock.
When that wait ran out with the driver still alive, the bootstrap refused with "driver did not take its driver lock; see the driver log for why the driver exited".
The driver had not exited, though: it went on starting, took its lock later and drove the run.
Batten's Run-Shed row read that refusal as a hard spawn failure and failed the row,
so batten showed `failed` while its inner run went on to Finalize.

- `internal/shedrun`: a new envelope kind, `StartDriverStartingKind` (`driver_starting`),
  for a spawned driver that is still alive but missed the bootstrap's wait for its lock.
- `internal/loomcli`: the handshake's deadline refusal carries that kind.
  Its message now says the driver is alive and may still be starting,
  names `lym loom status` as the way to watch it take the run,
  and keeps the driver log and `lym loom start` for a driver that exits without the lock.
- `internal/battencli`: `childSpawnError` maps the kind to a new sentinel, `battenshed.ErrChildDriverStarting`.
- `internal/battenshed`: the inner-run row reads a spawn wrapping `ErrChildDriverStarting` as no failure.
  It writes no spawn confirmation and yields.
  The next pass finds the child running and unconfirmed;
  once the driver holds its lock, the existing adopt path records the confirmation and spawns nothing.
  A late driver that dies instead is respawned as any driverless running child is.

## Design decisions

- **The fix sits at the refusal, not in a longer wait.**
  A longer handshake would hold every bootstrap longer and still have a deadline a slow start can miss.
  A distinct refusal lets batten wait across passes, where it waits on every other condition, with no blocking inside a pass.
- **Probing for a driver right after the failed spawn would not help.**
  The refusal comes when the driver has not taken its lock;
  a probe a few milliseconds later almost always sees the same thing.
  The adopt check therefore runs on later passes, where it already exists.
- **A late-driver refusal counts toward the respawn cap.**
  While a slow driver has not taken its lock, the next pass respawns the child, and each respawn may start another driver.
  Counting the refused attempt like a successful one bounds how many can stack.
  Drivers that start late race for the one driver lock: the loser refuses at once and exits.
- **Other refusals still fail the row.**
  A bootstrap that fails for any other reason is still a hard error that a resume retries.

## Tests

- `TestInnerRun_LateDriverIsAdoptedOnALaterCall`: a spawn refused as still starting yields with nothing confirmed,
  and the next Call adopts the driver once its lock is held, with no second spawn.
  It fails on the old code, where the refusal is a hard error.
- `TestInnerRun_RespawnCapStopsWithoutProgress` gains a case: respawns refused as still starting stop at the cap.
- `TestChildSpawnError` gains a row: the `driver_starting` kind wraps `ErrChildDriverStarting` and no other sentinel.

## Merge danger

**Door:** two-way
**Blast radius:** batten
