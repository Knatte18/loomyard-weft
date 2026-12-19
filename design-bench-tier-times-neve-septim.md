# Measure whole-tree tier 0, 1 and 2 wall times on Neve alone and on Septim

`bench-tier-times-neve-septim` · Task · research, gate, farm · running · Code-Burler-Review

## Question

How long does each gate tier take over the whole tree now, on Neve alone and on Septim,
and is that lower than before the gate-speed work?

## Calls

The writer runs each call from its own pane in the task worktree, at once, with no wait for a quiet machine:

1. `lym gate test --tier 0 --no-carry --host local`
2. `lym gate test --tier 1 --no-carry --host local`
3. The same two with `--host farm`, which run on Septim.

Four calls, one repeat each, no other inputs.
`--no-carry` keeps a green run of the unchanged tree from skipping a tier.

Tier 2 is not called, since the hub's gate refuses a run's agents a whole-tree tier 2 call.
Its figures come from `lym gate report`: the newest whole-tree finalize records on each host that ran tier 2.

## Report

A file under `docs/research/` with one row per tier and host: wall seconds, tests run, CPU seconds,
and the load during the call: the other runs going and the load average on that host.
Compare with the earlier figures `lym gate report` holds for whole-tree calls before 2026-12-16,
naming the records it compares and saying where the load makes the comparison weak.
