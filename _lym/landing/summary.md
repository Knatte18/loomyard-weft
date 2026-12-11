# Run watch: post no halted stop for a run that has resumed

The dobby's run watch could post `halted` stop lines for runs that were running, as seen at `Code-Bouncer`:

```
[run watch] reed-replay-rewrap: halted; batten running at Run-Shed; child running at Code-Bouncer; since ...
```

Each such line woke the orch for a stop that was not there.

The listing derived a run's state from the child's status file and read that file's modification time later.
A child resumed in between left a `halted` state paired with the time of the newer `running` status.
The watch then read that status, and `watchStop` took the derived `halted` as a stop on its own.

## What changes

- `battencli` judges each run through `judgeRun`, which requires the child status file's modification time to hold
  across the read and the judgment.
  `RunView.ChildStatusModified` therefore dates the child that `RunView.Run` was derived from.
- `watchStop` no longer takes a derived `halted` as a stop of its own while the child part of the reading is current:
  read this tick, or unchanged since the last read of a child status that is there.
  The child's own state tells the stop.

## Design decisions

- Over a child part that is stale or missing, `halted` is still a stop.
  With no child status file in the task worktree, the state may derive from a record elsewhere.
- `arbiterHoldsStop` counts a derived `halted` as the child's halt,
  so a stop the arbiter holds stays untold when the child does not read.
- A child written after the runs were listed now defers the run's whole reading to the next tick.
  Before, a run with an earlier reading kept that reading's child part and went on with the newly listed batten state.
- `judgeRun` makes at most `maxJudgePasses` passes.
  A run whose child status is written during every one is left out of the tick with one Warn per episode.
- Locating a run's pair now happens before the judgment.
  Only `lymcwd.ErrInvalidAnchor` still fails the whole listing; any other failure there leaves out that run alone.

## To check

- The added tests are in `internal/dobbyengine`.
  None covers `judgeRun` or the new error handling in `dobbyRunViews` (`internal/battencli/dobbyreads.go`).

## Merge danger

**Door:** two-way
**Blast radius:** dobby
