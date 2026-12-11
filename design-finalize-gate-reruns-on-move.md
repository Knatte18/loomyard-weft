# Finalize gate reruns every time the parent branch moves, docs-only moves included

`finalize-gate-reruns-on-move` · Task · bug, landing, gate

Depends on: [`finalize-whole-tree-again`](design-finalize-whole-tree-again.md)

Imported from [issue #444](https://github.com/Knatte18/loomyard/issues/444).

## Seen

A beam task's Finalize row ran its gate (tier 0 and tier 1, scope all) three times in a row,
about 23 minutes of test wall time in total, before the task could land.
Its parent branch moved twice while it waited:

- 17:54 a sibling task landed a code change on the beam branch;
- 18:26 another sibling landed a change touching only `*.md` files under `doc/`.

The finalize gate calls started at 18:14, 18:28 and 18:39.
The 18:28 call started two minutes after the docs-only landing,
although the hub's gate config lists `inert_paths: ["*.md", "doc/*"]`.
`lym gate report` shows `tier_runs: 5` and `wall_seconds: 1404.6` for finalize.

In a .NET hub, tier 1 alone takes about ten minutes, so every move of the parent costs a full rerun,
and with several siblings landing close together a task can wait on gate reruns longer than its own work took.

## Expected

1. While a task's Finalize gate runs, the parent branch holds still for it:
   a landing queue, or a hold that lets a sibling land only after the running finalize lands or fails.
2. A parent move that touches only inert paths does not restart the gate.
