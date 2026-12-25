# A farm held to fewer CPUs stops runs on false CPU cost findings

`farm-cpu-baseline-noise` · Task · bug, gate, farm · draft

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

## Idea

- Judge CPU seconds against a baseline only when the farm had the CPUs it has when that baseline was measured.
- Where the farm cannot tell, take a CPU rise as a finding only when a count rose with it, such as processes or git calls.
- Record no CPU baseline from a run on a farm held to fewer CPUs.

## Also under the same limit

`TestFarmLeaseFlowsOnOneLiveFarm/FarmAttempt/the_farm's_timeout_flag_gives_the_tier_timeout_line` failed once and passed when run again:
its tier timeout is 1 s, and the farm run ended with no result before the timeout line came.
Make it hold on a farm with few CPUs.

The finding came back for other packages at each new gate call: `internal/hubgeom` in `auto-button-inherit`,
and `contracts/stencils`, `internal/boardcli` and `internal/boardengine` in `run-note-default-project`.
