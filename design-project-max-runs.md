# Let a project cap how many of its tasks run at once

`project-max-runs` · Note · feature, board, dobby

## What was seen

On 2026-12-24 the operator wanted the rewrite of the repository's comments in a project of its own with at most two runs at once.
A project has no such limit: `beam.max_runs` counts all runs of a worktree, and `lane` only orders starts.
Eight parts of the rewrite were released together and started together, and the account's limit on agents at once stopped many of their agents.

## Workaround used

The parts wait on each other through `depends_on` in two chains, and two that had started are held with `lym tender pause --hold`.
A chain also makes a part wait for the one before it when a slot is free elsewhere, and it reads as a dependency that is not real.

## Idea

A project's board entry carries the most runs its tasks may have going at once.
The dobby starts no further task of the project while that many are in flight, whatever slots `beam.max_runs` leaves,
and `lym beam status` names the limit as what a waiting task waits on.
A run held or parked before its agents work counts as `beam.max_runs` counts it today.
