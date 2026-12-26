## Goal

```markdown
## Operator decision (2026-12-25, changed 2026-12-26)

Filed on the operator's order.
It no longer waits for the memory test on Septim: the operator turned the farm on for this measurement on 2026-12-26, before that test.
The memory of Septim is therefore not cleared.
A compiler or .NET runtime crash with no failing test may come from it: name each one in the report, and count it as no result of the load.

Operator, 2026-12-26: it may use the whole of Septim, but only while the operator is not playing there.
Before each round the writer asks the parent whether Septim is free, and waits for the answer.

## Question

Septim offers six run slots, on 32 threads and 32 GB of memory for WSL.
Do six whole gates at once pass there, how much memory do they use, how long do they take, and is there room for more slots?

## Known

`docs/research/farm-new-cpu-gate-times.md` holds the measurements so far:
a lone `tier2` gate takes 53 to 54 s at 32 threads, and two at once 78 s.
More than two at once is not measured.

## What to run

`tier2` of `lym gate test --gate finalize --host farm`, with the method of that report and on one of its two commits:

- three at once, two rounds;
- six at once, two rounds.

That is 18 gate calls at most, started at once in each round, with no wait for a quiet machine.
`--host farm` keeps every call off Neve; a call that gets no farm is a lost call, not a result.
The writer runs them from its own pane, in throwaway worktrees of their own.
It does not log in to Septim: it asks the parent for the peak memory of WSL and the CPUs the farm was allowed during each round.
Where another program holds the farm to fewer CPUs, say so, since the times then do not compare.

## Report

Add the figures to `docs/research/farm-new-cpu-gate-times.md`: wall time, CPU time, failed tests by name, peak memory, and the load during each round.
Say whether more than six slots are worth trying, and what limits them.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-26): Septim's memory counts as sound

Decision: Septim's memory counts as sound, and no memory test is planned. Drop the reservation in the entry about uncleared memory. Still name a compiler or .NET runtime crash in the report, with its log, as a crash of unknown cause.

Rationale: Operator, 2026-12-26: the RAM is not faulty; they play much on that machine and would have noticed.

### Added after Discussion (parent, 2026-12-26): One round of four replaces the second round of six

Decision: Round D, the second round of six at once, is dropped. One round of four at once takes its place. With the warm-up that makes 17 calls at most.

Rationale: Round C filled the RAM root: five of six tier2 runs lost their verdict to 'no space left on device', and another task's run did too. The cause is space, so a repeat of six would cost other tasks' runs again and tell nothing new. Four tells whether one more than three fits, which the slot count hangs on.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
