# Run untented with tenting n/a on a machine without Landlock, and switch tenting in Reed

`tenting-na-without-landlock` · Note · feature, shuttle, reed

Depends on: [`tent-git-grants-drop`](design-tent-git-grants-drop.md)

## What was seen

On a machine whose kernel lacks Landlock ABI 9 (Linux older than 7.1), such as OSL46,
a tented start goes on with tenter's `not enforced` line, and the file grants are not enforced.
The session looks tented but is not.

## What lym does instead (operator, 2026-12-13)

lym runs on such a machine as it does anywhere else, with no refusal, warning or extra step.
Tenting has three states, shown where the operator sees a session's state, such as Reed's status bar:

- `on`: tenting is set and the kernel enforces it.
- `off`: tenting is not set.
- `n/a`: the kernel cannot enforce it; sessions start untented, whatever `shuttle.tenting` says.

lym probes Landlock once per start and never starts tenter where it would not enforce.
No guard refuses a start for a missing Landlock: `tentGuards` and the prime refusal apply only in state `on`.

## Reed switch

On a machine where tenting can be `on`, Reed has a switch between `on` and `off`,
which writes `shuttle.tenting` at the layer the operator picks;
on a machine in state `n/a` the switch shows `n/a` and does nothing.
