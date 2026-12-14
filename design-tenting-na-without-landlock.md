# Run untented with tenting n/a on a machine without Landlock, and switch tenting in Reed

`tenting-na-without-landlock` · Note · feature, shuttle, reed

## What was seen

On a machine whose kernel lacks Landlock ABI 9 (Linux older than 7.1), such as OSL46,
a tented start goes on with tenter's `not enforced` line, and the file grants are not enforced.
The session looks tented but is not.
The code-store write probes and the prime refusal of 38da69d6a already step aside there,
but the older check on lym's per-user state directory can still refuse such a start.

## What lym does instead (operator, 2026-12-13)

lym runs on such a machine as it does anywhere else, with no refusal, warning or extra step.
Tenting has three states, shown where the operator sees a session's state, such as Reed's status bar:

- `on`: tenting is set and the kernel enforces it.
- `off`: tenting is not set.
- `n/a`: the kernel cannot enforce it; sessions start untented, whatever `shuttle.tenting` says.

lym probes Landlock once per start and never starts tenter where it would not enforce.
No guard refuses a start for a missing Landlock: `tentGuards` and the prime refusal apply only in state `on`.

`lym machine setup` (16d7b7e7e) also judges the kernel: for a live hub with `shuttle.tenting` on,
it reads the Landlock check as refused and exits non-zero where the kernel fails it.
That report takes the state `n/a` into account too.

## Reed switch

On a machine where tenting can be `on`, Reed has a switch between `on` and `off`,
which writes `shuttle.tenting` at the layer the operator picks;
on a machine in state `n/a` the switch shows `n/a` and does nothing.

`configengine` takes `shuttle.tenting`, a confinement key, only in the hub's default layer
(`internal/configengine/layers.go`), so there is no other layer to pick today.
The hub view's tenting switch, not yet built, writes that layer and shows only `on` and `off`;
it gains the `n/a` state with this work.
