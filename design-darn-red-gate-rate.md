# Research: why darn writers hand a red gate to the fixer far more often

`darn-red-gate-rate` · Task · research, loom, gate · starting · Worktree-Create

## Seen (2026-12-02)

Measured from Claude Code transcripts of 258 darn runs since 2026-11-25 (scripts and tables in `.scratch/fixer-wait/` in the prime):

| | since 2026-11-25 | baseline 2026-11-08 |
|---|---|---|
| darn runs that needed a gate fixer | 78% | 50% |
| median fixer episode | 515 s | 409 s |
| p90 fixer episode | 1,162 s | - |
| episodes over 10 min | 45% | - |
| episodes handed back to the writer | 23% | 34% |

The baseline is `docs/research/loom/darn-writer-anatomy-2026-11-08/report.md`.
Darn fixers cost about $72 in the period, about $0.34 an episode and 8% of the darn writer's cost.

## Scope

Find why the darn writer hands a red gate to the gate fixer far more often than on 2026-11-08.
Candidates to check: the writer skipping or narrowing its own gate before handing over, tests or tiers that changed, flaky tests, or task size.

Exact cap:

- 20 darn runs since 2026-11-25 whose writer handed a red gate to the fixer, and 10 from before 2026-11-10 for comparison.
- Inputs are the existing Claude Code transcripts under `~/.claude`, `~/.claude-account1` and `~/.claude-account2`, gate run records in `_bolt/.lym/gate/runs/`, and the repository history; no new runs, no models spawned for measuring.
- For each run: which tier and tests were red, whether the writer ran the gate itself before the hand-over, and what the fixer changed.

## Output

A report under `docs/research/loom/`, with the per-run table, the causes ranked by share, and which fix each cause points to.
It also names what a durable record of each fixer episode should hold, as input to `fixer-outcome-record`.
