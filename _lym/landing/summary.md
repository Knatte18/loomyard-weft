# Keep a loaded farm connected; size farm tier runs by the farm's threads

A stall of under a minute, such as memory pressure causes, no longer drops the farm.
A gate call that finds the farm lost waits up to 30 s for its redial before it runs on this machine.
A tier run on a farm is now sized by the farm machine's thread count, not by the hub machine's tier settings.

## Keeping a loaded farm connected

- `farmwire.DefaultTiming` raises the silence bound from 15 s to 1 min, so a live peer stalled for tens of seconds keeps its connection.
  The heartbeat stays at 5 s.
  A peer that has truly died is now noticed after a minute instead of 15 s.
- `farmserve` dialled each candidate with the silence bound as its timeout.
  It now has its own 15 s `dialTimeout`, so an unreachable candidate delays a dial pass no longer than before.
- The listener records the farm it lost, with the time, in its state record (`State.Lost`), until a farm is held again.
  `State.Redialing` reports a lost farm less than `RedialGrace` (30 s) old.
  The record is written before the lost farm's runs end, so a gate call such a run refuses reads the farm as lost.
- `gatecli` treats a redialing farm as not yet down.
  A run that finds the farm so, before it waits or when its farm request fails, prints one line and reads the farm once per choice period.
  It weighs the machines again when the farm is back or the grace has passed, measured on the monotonic clock.
  A farm request that fails once the farm holds a newer connection than the request was made on is made again.
  A run already waiting on the farm keeps its last weighing meanwhile, and a run waiting on this machine stays here.

## Farm parallel settings

- The farm's `Hello` carries its hardware thread count (`Threads`, 0 from an older build), and `lymfarm` fills it from `runtime.NumCPU()`.
  The listener keeps it in the held farm's state record.
- A run placed on the farm renders the tier's `{parallel}` with the farm's count for the commands and the prebuild alike.
  It also replaces a `GOMAXPROCS` the tier's env sets with that count.
  A tier that sets none keeps Go's default on the farm.
- The new key `gate.farm.tier_parallel` maps a tier name to another count for that tier.
  It takes a machine override, is empty in the template, and refuses an entry that is not an integer of at least 1.
  An entry for an undeclared tier is dropped with a warning, as for `gate.tier_parallel`.
- A farm that names no thread count, a run that falls back to this machine, and a rerun here all keep the caller's own tier settings.
- `docs/gate-farm.md` gains a section on this.

## Design decisions

- The count is read on the hub side: `gate.farm.tier_parallel` is hub config with a machine override, not a setting the farm host stores beside its registration.
  A farm host's own value is its thread count, which it reports on connect.
- Waiting for the redial is bounded by `RedialGrace`, so a farm that is really gone still lets the run go local after 30 s.

## To check by hand

- Whether a farm-host-side setting, kept beside the farm's registration, is wanted instead of the hub-side `gate.farm.tier_parallel` key.
- A new measure of `tier1` and `tier2` on Septim with these settings was not run.

## Merge danger

**Door:** two-way
**Blast radius:** gate
