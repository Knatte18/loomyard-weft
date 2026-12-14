# Throttle a farm machine for a while, from the CLI or reed's status bar

A farm machine that is also a desktop lags under the farm's full load.
Holding it back took a hand edit of the gate config, which stays in force until someone remembers to undo it.
This adds a throttle that ends by itself and leaves the config alone.

- `lym gate farm throttle on [--for <duration>] [<farm-machine>]` holds a farm machine at one slot and `-p=2`,
  for every tier sent there by any hub on this machine.
  It lasts 4h by default, or until `lym gate farm throttle off`.
- `lym gate farm throttle status` lists each paired farm machine and its throttle.
  A bare `lym gate farm throttle` prints help, as other command groups do.
- A run placed under a throttle records `throttled_until` in its placement record,
  and its summary line says `farm-throttled` after the host.
- reed's status bar gets a farm field for a hub paired with a farm machine:
  farm up or down, `beam.gate_host`, and an active throttle with its end.
  A click on it runs the same `throttle on` or `off` verb.
- A hub now pairs with one farm machine at a time:
  `lym gate farm pair` against another machine drops the hub from the earlier machine's record and rewrites that setup script.

## Design decisions

- The throttle is machine state, `throttle.json` in the farm machine's directory under the per-user lym state directory.
  While none is on, `gate.farm.slots` and `gate.farm.tier_parallel` apply as before.
- The one slot is enforced on this machine, by a file lock a run takes before it asks the farm for a lease.
  The farm server's own slot count is unchanged, so another machine sharing the farm is not held back.
- The throttle's parallel of 2 replaces `gate.farm.tier_parallel`, even where that names a lower count.
- A run already running on the farm keeps its settings.
  A run still waiting for the farm when a throttle starts asks again, so that it takes the slot first.
- The throttle in force when the lease is granted decides the run's parallel.

## To check

- Under a throttle, this machine's runs reach the farm in the order they win the slot's lock, not by priority
  (`holdThrottleSlot` in `internal/gatecli/farmthrottle.go`).
- A run choosing between this machine and the farm does not count the runs waiting for that lock, in the same place.
  It can therefore underestimate the farm's wait while throttled.
- No added test clicks the farm field in a live bar or runs a throttled tier on a real farm machine.
  Try `throttle on` with a farm paired, run a tier there, and click the field off and on.

## Merge danger

**Door:** two-way
**Blast radius:** gate
