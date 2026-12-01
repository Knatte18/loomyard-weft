# A decision record can assign a run a hub-wide config write that its task session is refused

`decision-assigns-hubwide-write` · Note · bug, config, loom

Imported from [issue #336](https://github.com/Knatte18/loomyard/issues/336).

## What happened

A run's decision record told the run itself to apply a hub-wide gate setting with `lym config gate --set`.
A Code-Review blocking fix asked for the same write.
The verb refused it, because `gate` is a hub-wide module and the write came from a task session:

> a hub-wide config write is refused from the task session <strand>; way forward: the operator or the hub orch runs the write from the prime worktree

The refusal text is quoted from `internal/configcli/hubwide.go`.
The fixer could only defer the one blocking finding to the parent.

## Why it is abnormal

The write guard is working as designed.
The defect is that lym let a decision assign the run a step the run is never allowed to perform.
The record was approved, and the mismatch surfaced only at code review, as a blocking finding that no agent in the run could resolve.

## What to do

A decision that hands a hub-wide config write to a run should name the hub orch or the operator, working from the prime worktree, as the one that applies it.
Candidate places to enforce this:

- the guidance for the steps that write and review the decision record and the plan, which should state that a task session cannot write a hub-wide module (the list is in `lym config --help`);
- the review guidance, so a reviewer routes such a finding to the parent instead of asking the fixer to run the verb.

Provenance: task `gate-test-parallel-12`, note `burler-code-r1.md`.
