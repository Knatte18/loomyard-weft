# Measure gate parallelism on Neve at -p 4, 6 and 8

`neve-gate-parallelism-bench` · Task · research, gate · starting · Worktree-Create

## Question

Neve runs each gate tier with `-p=4` and `GOMAXPROCS=4` on 12 threads when the farm is not reachable,
which is the common case whenever Septim is down (`docs/research/finalize-webster-gate-time.md`, finding 4).
Find whether a higher value shortens a whole-tree tier2 call on Neve without slowing the agents' work beside it.

## Caps

- Three settings: `-p=4`/`GOMAXPROCS=4`, `-p=6`/`GOMAXPROCS=6` and `-p=8`/`GOMAXPROCS=8`.
- One whole-tree tier2 call per setting on Neve with `--host local`, at most one repeat each, six calls at most.
- The calls run from the run's own worktree, one at a time, at a moment when the hub runs at most two other runs; the report notes how many ran.
- Times are compared only between these calls on the same machine.
- No change to the gate's config or code.

## Report

The report lands under `docs/research/` as the run's commit.
It gives each setting's wall time, CPU time and processes from `lym gate report`,
and the load of other runs during each call, and recommends a value or none.
