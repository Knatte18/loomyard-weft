# Bench the gate time of the landing, fabric and git packages before and after their test cut

`landing-fabric-gate-bench` · Task · research, testkit · starting · Worktree-Create

Depends on: [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md)

## Goal

Measure whether `test-cut-landing-fabric` changed how long the gates of the packages it touched take.
The operator asked for this on 2026-12-22, before `landing-fabric-cut` is released: the run time before that task landed and after it, over its own packages alone.

## The two trees

- After: the commit on `main` where `test-cut-landing-fabric` landed.
- Before: that commit's first parent.

Nothing else may differ between the trees, so never use this task's own HEAD as either of them.
Give each tree its own bench worktree, made with `lym fabric add` from this task's worktree and set to its commit.
Remove both once the report is written.

## Packages

`internal/landingshed`, `internal/landingcore` (after only, since the task made it), `internal/fabriccore`, `internal/fabricengine`, `internal/fabriccli`, `internal/pairteardown` and `internal/gitrepo`.
Name them all as explicit targets of one gate call; never run the whole tree.

## Runs

- Use `lym gate test --host local --no-carry -C <bench worktree> --tier <n> <targets> -- -count=1`, so neither an earlier pass nor Go's test cache answers.
- Both trees run on Neve: the farm is away, and the comparison needs one machine.
- First one discarded tier2 call per tree, to warm the build cache.
- Then, per tree: 5 calls of tier0, 5 of tier1 and 3 of tier2.
- Alternate the trees, and swap which goes first in each pair of calls.
- That is 28 calls in all, and the cap. A call that fails or is cut off may be repeated once, and the report names it.
- Never run two bench calls at once. Do not wait for a quiet machine: record the load average at the start of each call instead.

## Report

Commit it as `docs/benchmarks/landing-fabric-gate-time.md`, the answer first: faster, slower or no measurable change, by how much.

- Per tier and tree: wall seconds of each call, their median and spread, CPU seconds, tests run, processes and git calls.
- Per package and tier: median elapsed seconds, CPU seconds and git calls, before and after.
- Call a difference real only when it is larger than the spread between calls of the same tree; counts of processes and git calls carry more weight than seconds.
- For each package whose git calls or time rose, name the tests that account for the rise.
- Test and production lines per package, before and after, with comment lines apart.
- List every test that ran on one tree and skipped on the other, since it would skew the comparison.

Change no production code and no test.
Write no analysis script in Python: this is a Go repository.
