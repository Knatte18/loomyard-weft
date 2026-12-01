# A loaded farm stays connected, and a farm host runs tiers with its own parallel settings

`farm-silence-and-parallel` · Task · bug, enhancement, farm, gate

Depends on: [`farm-self-update`](design-farm-self-update.md)

Keeps a loaded farm connected instead of sending its calls local,
and lets a farm host run tiers with its own parallel settings.

## The silence bound may drop a loaded farm

### Seen (2026-12-01)

`gatecli-tests-memory-farm` could not reproduce why a farm call fell back to this machine under load.
Its writer found no short dial or grant timeout on the route: the lease request has no timeout and the listener start bound is 30 s.
The one short bound left is the farm connection's 15 s silence in `farmwire.DefaultTiming`.
A stall under memory pressure can drop the farm, and a call in the redial gap reads "no farm is connected" and runs locally.

### Idea

Check whether the 15 s silence bound drops a live but loaded farm, and whether a call in the redial gap should wait for the redial rather than fall back.

## A farm host runs tiers with the hub machine's parallel settings

### Seen (2026-12-01)

Septim's gate measure (`docs/research/gate/septim-gate-measure.md`) ran with Neve's tier environment, `-p=4` and `GOMAXPROCS=4`.
Septim has 16 threads and used about 6 of them; `tier1` took 136 s against Neve's 170–237 s, and `tier2` 80 s against 82–100 s.
The tier settings are sized for the hub machine and travel unchanged to a farm host.

### Idea

A farm host carries its own parallel settings for each tier, `-p` and `GOMAXPROCS`, beside its registration,
defaulting to its thread count rather than the hub machine's tier values.
A new measure on Septim with those settings is left to R1 `septim-farm-trial`, since the run cannot rely on Septim being up.
