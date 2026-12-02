# A loaded farm stays connected and runs tiers at its own parallelism

## Why

A farm under memory pressure could stall past the 15 s silence bound of `farmwire.DefaultTiming`.
The listener then dropped it, and a gate call that read the listener's state before the farm dialled again saw "no farm is connected" and ran on the caller's machine.
Separately, a tier run sent to the farm carried the caller's tier settings unchanged (`-p=4`, `GOMAXPROCS=4` on this hub), sized for the caller rather than the farm machine.

## What changes

### The silence bound and the redial

- `farmwire.DefaultTiming` keeps its 5 s heartbeat and raises the silence bound to one minute.
  A live farm that load stalls for tens of seconds keeps its connection.
- The listener's state record gains `lost`, the machine and time of the last farm whose connection it lost.
  `drop` writes it before it ends the farm's runs, and `hold` clears it.
  `farmlisten.RedialGrace` (30 s) and `State.Redialing(now)` say whether the lost farm is still expected to dial again.
- In `internal/gatecli`, `listenerLeaser.Farm` returns an error wrapping `errFarmRedialing` while the farm is redialing.
  `placeTier` waits out such a redial before it weighs the two machines:
  it prints one line, then reads the farm once each choice period until the farm is back or the grace has passed.
  A run that already waits keeps the farm's last weighing during a redial instead of moving its wait to this machine.
  A farm request that fails while the farm is redialing waits for the redial and then weighs the machines again, so the request is made once more.
  A farm request that fails for any other cause still falls back as before.
- The choice period is injectable through `execution.choicePeriod`, so the new test does not wait out real seconds.

### The farm's own parallel settings

- `farmwire.Hello` gains `threads`, the farm machine's hardware thread count.
  `lymfarm` fills it from `runtime.NumCPU()`, and the listener records it on the connected farm.
  The field is appended to `Hello`, which earlier ends ignore, so `ProtocolVersion` is unchanged.
- The new config key `gate.farm.tier_parallel` maps a tier name to a count of at least 1.
  It is an open map with a machine override, like `gate.tier_parallel` and `gate.farm.listen`, and is empty in the template.
- `farmTierRun` gives the farm attempt the tier's `gate.farm.tier_parallel` count, or else the farm's thread count.
  That count becomes the tier's parallel, which `{parallel}` renders in the commands, the env and the prebuild.
  It also replaces a `GOMAXPROCS` the tier's env sets.
  A farm that names no thread count, and the one local rerun after a farm attempt, keep this machine's settings.

Docs: the package docs of `farmwire`, `farmserve`, `farmlisten`, `gateslot` and `gatecli`, `docs/gate-farm.md` (a new "Parallel settings on the farm" section) and `docs/overview.md`.

## Design decisions

- One count per tier sets both `-p` and `GOMAXPROCS`, as the hub's tiers set both to the same value.
  The default is the farm's thread count, as asked for, even though a farm with more than one slot can then run more threads than it has.
  `gate.farm.tier_parallel` is the way to lower it per tier.
- `GOMAXPROCS` is replaced only when the tier's own env sets it.
  A tier that sets none keeps Go's default on the farm, the farm's thread count, and its farm run sees the same environment as a local run.
  The farm route only takes `go-json` tiers, so the Go variable is named as one constant in `farmattempt.go`.
- A failed farm request is retried only when the listener reports the farm as redialing at that moment.
  So a farm that refuses for another cause, such as one that is down for an update, cannot loop the request.
- The status reason for a redialing farm in `lym gate status` is unchanged; it still reads "no farm is connected" during the gap.
- A new measurement on the farm machine with these settings is left to separate work, since this change cannot rely on that machine being up.

## Tests

- `farmwire`: the `DefaultTiming` subtest now expects a one-minute silence bound.
- `farmlisten`: the farm-connection subtest checks the recorded thread count, the `lost` record after the farm leaves, `Redialing` inside and past the grace, and that a farm held again clears `lost`.
- `gatecli`: `TestFarmAfterRedial` drives the real listener's state record.
  A farm lost a moment ago is waited for until it is back, and one lost past the grace is not waited for.
  `TestFarmTierRun` covers the thread default, a tier's own entry, an entry for another tier and a farm that names no thread count.
- `farmwire`: `TestDecodePairing`'s pinned `Hello` field list gains `threads`.
- `gatecli`: `TestRereadListenerConfig` expects the template's empty `gate.farm.tier_parallel` map.
- `gateslot`: `TestLoadConfig` rows load `gate.farm.tier_parallel` counts, including a string written by `--set`, and refuse a count of 0.

## Merge danger

**Door:** two-way
**Blast radius:** farm
