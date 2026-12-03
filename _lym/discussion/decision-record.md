## Goal

```markdown
## Seen (2026-12-03)

`fabric-redesign-measure` checked out an older commit detached in its own code worktree for a before measurement, as its parent allowed.
The dobby's catch-up from origin then failed on that run's push (`gitrepo: HEAD is detached ... not on a branch`),
and the dobby scheduled nothing for the whole hub until the run checked its branch out again.

## Idea

One run's detached HEAD should not stop the dobby's catch-up for every other run.
The catch-up skips a run whose code worktree is detached, as it would a run with nothing to push,
reports it once, and goes on scheduling; the push of that run waits until its branch is checked out again.


## From issue #376

Imported from [issue #376](https://github.com/Knatte18/loomyard/issues/376).

## What happened

A task measuring the "before" side of a change detached HEAD in its own task worktree.
That stopped the dobby's catch-up push, and with it scheduling in the whole hub, until the orch reported it.
Nothing warned of this when the measurement calls were planned and granted.

## Why it is abnormal

One task worktree in a detached HEAD state should not stop scheduling for every other task in the hub.
The effect was also silent at the points where it could have been avoided: when the calls were planned and when they were granted.

## What to do

- Make the catch-up push skip or report a worktree with a detached HEAD, and keep scheduling the rest of the hub.
- Give measurement of a "before" side a supported way that leaves the task worktree on its branch,
  or have the instructions for planning and granting such calls forbid detaching HEAD there.

Provenance: task `fabric-redesign-measure`, note `Darn-Write.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - mid-run-detach-unreported (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
