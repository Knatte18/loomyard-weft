# Rank Go test packages by gate cost for a second test-cut wave

`test-cut-rank-by-cost` · Task · research, testkit, gate · draft

Depends on: [`test-cut-shuttle`](design-test-cut-shuttle.md), [`test-cut-webster`](design-test-cut-webster.md), [`test-cut-gate-report`](design-test-cut-gate-report.md), [`test-cut-reed`](design-test-cut-reed.md), [`test-cut-dobby-batten`](design-test-cut-dobby-batten.md), [`test-cut-board-creel-slack`](design-test-cut-board-creel-slack.md), [`test-cut-shed`](design-test-cut-shed.md), [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md), [`test-cut-loom-plan`](design-test-cut-loom-plan.md), [`test-cut-cli-misc`](design-test-cut-cli-misc.md)

## Why

The first test-cut wave cut test count but barely moved gate cost:
codexengine went from 63 to 48 top-level tests with 26 tier1 processes before and after.
The aim stays few broad tests over many narrow ones; a second wave picks where to start by cost.

## Scope

1. Read `lym gate baseline` and the cost records it rests on, after every wave-one task has landed.
2. Rank the Go test packages by processes spawned, git setups and gate cost, heaviest first, with the counts per package.
3. Name the pilot: the package whose tests would shed the most processes and git setups if folded into a few broad flows, with the tests to fold.
4. Commit the ranking as a report under `docs/benchmarks/`, and state the top ten and the pilot in the change description.

Run no `cmd/testtiming` and no redundancy measurement.

## After it lands (the orch's steps, operator 2026-12-19)

- The orch files one tapestry task for the pilot package in project test-cut, aimed at fewer processes and git setups through broad flows.
- When the pilot lands, the orch compares its process and git-setup counts before and after.
  If they fell clearly, the orch files tasks for every further package of the ranking at once, so the runs fill `beam.max_runs`: the aim is to use the quota to about 95 percent by the next morning.
  If not, the orch files nothing more and puts the result to the operator as a user note.
- A pilot or research run that stops on something the orch cannot settle is a knock-off, never a new round.
