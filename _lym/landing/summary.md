# Take the pusher lock over from a holder that stopped attempting

A background pusher that found its target's lock held exited at once, whatever the holder was doing.
After a suspend of the machine, long-lived pushers kept their lock but made no further attempt:
one board pusher held its lock for about 41 hours with the board's ledger entry owed and no attempt recorded,
while every new pusher a write started deferred to it and exited.
Nothing pushed the target until the holder was killed by hand.

## What changes

- **Holder record.** A pusher that takes its lock writes its pid to a holder file beside the lock (`<target>.holder.json` in the pusher directory), through `internal/state`.
- **Stall check.** A pusher that finds the lock held reads the target's push ledger entry and computes the latest time a live holder starts the next attempt.
  That time is the owed time or the last attempt plus the interval in force, and for a records target with no failure also the max age.
  A milestone or a push-now mark only ever brings an attempt sooner.
  When the clock is more than an hour past that time, the holder reads as stalled.
  The hour covers a live attempt that first waits out the machine's wait on its host, which grows to half an hour.
- **Takeover.** `Run` then ends the holder through `runproc.EndRecord` under the hub's owner, sparing its own pid and ancestors, and takes the lock.
  A holder registered nowhere is left running and logged.
- **Start.** `Start` and `StartIfAhead` treat a lock held by a stalled holder as free and spawn a pusher, which then takes over.
  The start reads the due time on the default timing.
  A hub with longer configured timing may so spawn a pusher that finds the holder live and exits, which costs nothing.
- **Clock.** The ledger's times are wall-clock times.
  The hours the machine slept count toward the grace, so the first pusher a write starts after wake takes over.

## Design decisions

- The landing target's entry after a landed attempt never reads as stalled.
  Its pusher may wait on the push-now mark alone, and the ledger records no time for when that mark was set.
- The holder's identity lives in a file of its own rather than in the ledger entry.
  A level target's entry is removed while its pusher still holds the lock, and a file beside the lock has a single writer, the holder.
- The trace logs from the incident show no line from the stalled holder after it started, so they don't show which wait it was blocked in.
  This change bounds how long any such stall can keep a target unpushed, whatever its cause.

## Tests

- `TestRun` gains three rows: a holder 41 hours overdue on the board is ended and the board pushed;
  a holder within the grace keeps the lock;
  a landing holder waiting on its mark keeps the lock however old its entry.
- `TestStart` gains a row where a lock held by a stalled holder still spawns the board's pusher.

## Merge danger

**Door:** two-way
**Blast radius:** runpusher
