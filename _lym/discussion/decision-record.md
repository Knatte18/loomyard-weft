## Goal

```markdown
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

## Reed switch (operator, 2026-12-14)

On a machine where tenting can be `on`, Reed has a switch between `on` and `off`.
It writes `shuttle.tenting` in the hub's default layer, the one layer `configengine` takes the key in
(`internal/configengine/layers.go`), so the switch is hub-wide.
On a machine in state `n/a` the switch shows `n/a` and does nothing.
The hub view's tenting switch writes the same layer and gains the `n/a` state with this work.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-f80563 -->
- Ruled by parent on 2026-12-15, on finding F1: n/a replaces the refusal, as built: the operator's 2026-12-13 decision says lym runs on a machine without Landlock with no refusal, warning or extra step, and machine setup takes the n/a state into account; a non-zero setup exit on every such machine would be that refusal.
<!-- /lym:ruling parent-f80563 -->
