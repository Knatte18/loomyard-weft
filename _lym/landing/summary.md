# Choose where tier runs go with beam.gate_host and --host

A tier run went to the farm whenever `gate.farm.enabled` was set and a farm was connected, and waited on the machine expected to finish first.
Nothing let an operator or a caller pick the machine:
running only the local side of a parity comparison meant stopping `lymfarm` on the farm host over SSH.

This adds a setting and a flag that say where a call's tier runs go:

- `auto` is the existing choice: the machine `gateslot.ChooseMachine` expects to finish first.
  It stays the default everywhere.
- `local` runs every tier run on this machine, never asks the farm, and does not start the farm listener.
- `farm` waits on the farm's slots alone.
  When no farm is connected, or the tier cannot go to a farm, the run stays on this machine, so a gate never waits on an absent farm.

`beam.gate_host` is a per-task beam setting, declared in `beamsetting` with its values and read through `dobbyengine.LookupGateHost`.
It is set and inherited like `beam.pull_request`: a worktree's own value, else its project's, else the prime's, whose template value is `auto`.
There is no per-gate key.
`lym gate test --host auto|local|farm` overrides it for one call;
any other value is refused with a way forward.

## Design notes

- `gateslot.Placement` gains `Pinned`.
  `ChooseMachine` still computes both finishes, then overrides the machine with the pin, so the reported finishes stay available.
  A pin to the farm while no farm is a candidate falls back to a local wait.
- `farmRoute` refuses the farm for `local`, so a `local` call never reaches the farm path.
  `farm` goes through the existing wait and move loop, and a wait moved back to the farm after an outage prints its own line, since no finishes were weighed.
- A setting that does not read prints its cause and a way forward, and the call places its runs as `auto`.
- The flag is forwarded to the detached runner, so an agent call keeps its choice.
- `dobbyengine`'s config spec lists `gate_host` as a per-task key with no category, and a value outside the three is refused when written.
  The key is in `beamsetting.TaskKeys` and in beam.yaml's template, so a fault there reaches every beam.yaml read, not only gate calls.

## To check by hand

- Run `lym gate test --host farm` with a farm connected, then with the farm stopped, and confirm the first waits on the farm and the second runs here.
- Run `lym gate test --host local` with a farm connected and confirm no run goes to the farm and the call starts no farm listener.
  A listener already live from an earlier call stays up, so stop it first when checking that.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
