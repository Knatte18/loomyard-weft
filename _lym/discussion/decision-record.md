## Goal

```markdown
## What was seen

On 2026-12-25 `auto-button-inherit` stopped at Finalize and `report-subdirectory-anchor` at Code-Burler-Fix,
both on `rose past its cost baseline on septim` for CPU seconds alone, in five packages and in one.
No test failed, and the process and git call counts were unchanged.

A Windows rule on Septim held WSL to CPUs 16-31, while WSL counts 32.
From about 17:00 every whole tier2 run there cost far more CPU than the runs at noon, on every branch:
`internal/reedengine` 80 to 166 s against 24 s, `internal/reedcli` 71 to 142 s against 21 s, `internal/loomcli` 130 to 177 s against 68 s.
The figures stand in `package_costs` of the gate's run records.

The re-run alone does not catch it, since it runs on the same farm under the same limit.
The way out both times was a call by the orch: a stated rise, which drops the packages' baselines, and a ruling.

Gaming mode (`lym peer gaming --cpus`) holds a farm to fewer CPUs on purpose, so each run that meets a game will stop the same way.
A baseline measured under such a limit is also too high afterwards, and hides a real rise.

## Measured: holding Linux to the same CPU count removes the cost

Whole `tier2` runs at `47f2b2b06` and `fce7dd22f` on 2026-12-25, one at a time, with `vmmemWSL` held to one CCD of Septim (16 of 32 CPUs):

| Linux and the runs | Wall s | CPU s |
|---|---|---|
| Linux has 32 CPUs, the runs are told 32 threads | 97 to 104 | 1596 to 1776 |
| Linux holds the farm to 16 CPUs, the runs are still told 32 (one run) | 77 | 639 |
| Linux holds the farm to 16 CPUs, the runs are told 16 (four runs) | 76 to 79 | 644 to 664 |

The runs of the first row shared the farm with small runs for part of their time.
Unheld at 32 threads the same tests cost 750 to 770 CPU seconds.
So the limit in Linux is what counts, not the thread count the runs are told:
with it, a held farm is about a quarter faster and its CPU cost stays near the unheld one.

`lym peer gaming --cpus` sets only the Windows side: the farm server reads `runtime.NumCPU()` once at its start and goes on telling callers 32.

## Idea

While gaming mode is on with `--cpus`, the farm is held to as many CPUs in Linux as in Windows:

- A runtime `AllowedCPUs` on the farm user's slice did this in the trial, set and undone with no restart; it needs root.
- Callers are told that thread count too, so `{parallel}` and `GOMAXPROCS` match, unless the hub sets its own.

Beside that, for a limit lym does not know of, such as another tool's rule:

- Judge CPU seconds against a baseline only when the farm had the CPUs it has when that baseline was measured.
- Where the farm cannot tell, take a CPU rise as a finding only when a count rose with it, such as processes or git calls.
- Record no CPU baseline from a run on a farm held to fewer CPUs.

## Also under the same limit

`TestFarmLeaseFlowsOnOneLiveFarm/FarmAttempt/the_farm's_timeout_flag_gives_the_tier_timeout_line` failed once and passed when run again:
its tier timeout is 1 s, and the farm run ended with no result before the timeout line came.
Make it hold on a farm with few CPUs.

The finding came back for other packages at each new gate call: `internal/hubgeom` in `auto-button-inherit`,
and `contracts/stencils`, `internal/boardcli` and `internal/boardengine` in `run-note-default-project`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - foldcpu-count-from-other-measurement (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
