# Research tasks say who runs trial programs and which rules they lift

A research task can ask its writer for things the writer's standing instructions forbid:
trial programs run from a shell, working directories under a system temp directory, or a program that refuses while `TMUX` is set.
Nothing said which side wins, so the writer had to decide on its own and spend time doing so.

## What changes

- `internal/heddleengine/board-policy.md`, the shipped board policy: the body of a `research` task now also states who runs each trial program and from which directory.
  The runner is the task's writer from its own pane, or the operator from a host shell.
  The body names each of the writer's standing rules it lifts for those programs, such as where scratch files go and the ban on processes started from the shell, and says when a program runs with `TMUX` removed from its environment.
- `contracts/stencils/darn/darn-fragment-report.md`, the report passage a darn writer gets when `darn.report_dir` is set, as the `research` profile sets it: the writer follows the body's runner and directory.
  A standing rule is lifted only when the body names it; every other rule and every shell guard still holds.
  When a run breaks a rule the body does not lift, or the body names no runner, the writer asks its parent which wins and waits.
  With no parent, the standing rule wins, and the report and the change description name each run it changed or left out.
  When the body names the operator as runner, the writer commits the program with its command and asks its parent for the operator's run and output.
- `internal/darnengine/doc.go` states the passage's new rule.

## Design decisions

- The rule lives in the report passage because only a run with a report directory, which is what the `research` profile sets, gets that passage; other darn writers see no change.
- A body cannot lift a shell guard: a guard refuses the command whatever the prompt says, so naming it as liftable would send the writer into a refusal.
- The unresolved case asks the parent rather than letting the task's body win by default, because the standing rules protect memory caps and scratch isolation that the task's author may not have weighed.
- No test was added: the change is prompt and policy wording only, and the existing `TestDarnSpec` row already checks that the passage renders after Step 4.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
