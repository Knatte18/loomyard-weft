# Commit card fixer edits apart; class Weave batch skew as build-skew

Two fixes, one to the card gate's cold fixer and one to how a Weaver stop on a build skew halts the row.

## The cold fixer's edits stay out of the card's commit

The cold fixer of a red `lym gate test --gate card` call was told to commit nothing.
An edit it made outside the card's work, such as a test helper in another package, then stayed uncommitted and went into the card's commit, so history and review credited the card with it.

- The fixer's prompt (`gatefix-body-card`) now has it commit each edit to a file outside the caller's uncommitted diff as its own `fix: <summary>` commit, staged by path, never with `-A`, `-u` or a directory.
  Its edits to files the card already touches stay uncommitted, since they are the card's work.
- The detached runner compares the tree the red run judged with the tree the fixer left.
  A path dirty afterwards that was clean before is an edit the fixer left uncommitted outside the card's work.
  The call then fails: stderr names the paths and the way forward (commit them on their own, then run the call again), and the exit is the re-run's, or 1 when the re-run passed.
- The Webster implementer's card-fixer paragraph tells the implementer to read the fixer's commits as well as the uncommitted diff.

Closes #487

## A build skew inside a Weave batch halts as `build-skew`

A stencil written by a newer lym build, met while rendering a batch prompt, reached the Weave row as a stuck reason.
The run halted `blocked`, the halt note classed it `escalation-to-human`, and the reason carried two ways forward: the skew's own (restart the driver on the current binary) and the generic "fix what the stop names, then re-step the Weave row".

- `weaverengine.Run` now returns a stop whose cause is a `stencilstore.NewerBoardCopyError` or a `configengine.NewerBuildError` as an error wrapping the new `weaverengine.ErrBuildSkew` and the skew's own error.
  This covers every stop Run turns an error into, from loading the state to the plan-level verify's fixers.
- `WeaverProducer` passes such an error on as the call's error rather than as a Stuck reason.
  The row halts `failed` with the skew in the error chain, which `loomengine.ClassifyHalt` already classes `build-skew`, and the stop carries the skew's way forward alone.

Closes #485

## Design decisions

- The fixer's out-of-card commits take the `fix:` subject every committing gate fixer uses, not `<card subject> (fix)`.
  They land before the card's own commit, and a `N: name (fix)` subject there would read in `git log` as the card already being reached.
- The fixer gets both a rule and a check, so a fixer that ignores the rule or dies mid-edit still cannot slip an edit into the card's commit.
  The check fails the call rather than committing the paths itself, since a commit of the code store from inside a tent goes through the agent's own git.
- The check compares dirty path sets, not file contents.
  An edit the fixer makes to a file the card already changed counts as the card's work and stays for the implementer to read.
- A failed halt of a producer is one the driver may still hand to a fresh driver of a newer on-disk build, so the skew's hand-over is kept.

## To check by hand

No tests were run while making the change.
The new cases are rows of `TestRunWithFixer` in `internal/gatecli/cardfixer_test.go`, and subtests of `TestRun` in `internal/weaverengine/run_test.go` and `TestWeaverProducer` in `internal/shedadapters/weaver_test.go`.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
