# Measure three and six whole gates at once on Septim

`septim-six-gates` · Task · research, farm, gate · draft

Depends on: [`septim-memory-test`](design-septim-memory-test.md)

## Operator decision (2026-12-25)

Filed on the operator's order. It starts once the memory test on Septim is clean.

Operator, 2026-12-26: it may use the whole of Septim, but only while the operator is not playing there.
Before each round the writer asks the parent whether Septim is free, and waits for the answer.

## Question

Septim offers six run slots, on 32 threads and 32 GB of memory for WSL.
Do six whole gates at once pass there, how long do they take, and is there room for more slots?

## Known

`docs/research/farm-new-cpu-gate-times.md` holds the measurements so far:
a lone `tier2` gate takes 53 to 54 s at 32 threads, and two at once 78 s.
More than two at once is not measured.

## What to run

`tier2` of `lym gate test --gate finalize`, with the method of that report and on one of its two commits:

- three at once, two rounds;
- six at once, two rounds.

That is 18 gate calls at most, started at once in each round, with no wait for a quiet machine.
The writer runs them from its own pane, in throwaway worktrees of their own.
It does not log in to Septim: it asks the parent for the peak memory of WSL and the CPUs the farm was allowed during each round.
Where another program holds the farm to fewer CPUs, say so, since the times then do not compare.

## Report

Add the figures to `docs/research/farm-new-cpu-gate-times.md`: wall time, CPU time, failed tests by name, peak memory, and the load during each round.
Say whether more than six slots are worth trying, and what limits them.
