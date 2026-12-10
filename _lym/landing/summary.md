# Re-measure gatecli's task-gate tier1 at a quieter load

Adds `docs/research/speed/gatecli-task-gate-remeasure-2026-12-10.md`,
which checks whether `internal/gatecli`'s tier1 time in a task's own gate meets its 20 s target
now that `2aebe620f` runs its four farm-rig tests at landing only.
That commit's own after calls read 23.8 s alone and 26.6 s beside a tier2 run, at loads of 28 to 31.

## Findings

`lym gate test --wait --no-carry --host local --gate darn-write ./internal/gatecli -- -count=1 -v`, two calls,
each after a read of the hub's gate status and the load average:

| Call | Test time | Wall | Load | Other gate runs |
|---|---|---|---|---|
| 1 | 10.9 s | 15.3 s | 10.3 | another worktree's `internal/loomcli` tier1 run, over the whole call |
| 2 | 10.7 s | 11.9 s | 12.3 | none |

- The package meets its 20 s target; the earlier 23.8 and 26.6 s were load, as no commit has touched `internal/gatecli` since.
- Its time is now that of its longest test, `TestGateTest_LiveFlowsOverOneHub` at 9.9 to 10.3 s.
- No further cut from the deep analysis's ranked redesigns is needed for the task gate, so none is picked.
  Rank 6, the one still open that bears on `internal/gatecli`, saves time only in the landing gate.

## What changed

- The new report, listed in `docs/research/README.md` under speed with `status: open`.
- The deep analysis's preamble outcome and its index entry name the measured figures and link the report.

## Design decisions

- `darn-write` is the task key used: it runs tiers 0 and 1 over the package, and tier0 is covered by tier1.
- Call 1 overlapped another gate run that started after the status read; it is kept and marked, and call 2 ran alone.

## Merge danger

**Door:** two-way
**Blast radius:** docs
