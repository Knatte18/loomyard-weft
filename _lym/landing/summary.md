# Run watch tells a normal landing in one line

At `beam.run_watch: stops`, the default, the run watch counted a child whose run is done as a stop.
A normal landing therefore posted two `[run watch]` lines: one when the child finished and the run went to `landing`, and one at `landed`.
Neither asks for any action, and each wakes the session that receives it.

`watchStop` in `internal/dobbyengine/runwatch.go` no longer counts a child state of `done` as a stop.
A normal landing now posts only its `landed` line, which still goes out under every autonomy level, so the receiver can follow the runs.
Every other stop is unchanged:

- a failed Land or Worktree-Teardown row leaves batten in a state other than running, which is a stop of its own;
- a halt, a pause or a cancel sets a derived state the watch counts as a stop;
- a child that is blocked, paused or failed is still a stop.

`beam.run_watch: rows` still tells every change, the child's finish included.

## Design decisions

- The rule is on the child's `done` state rather than on the derived state `landing`.
  A child that is done always reads as landing or a stronger derived state,
  and keying on the child state keeps the watch silent for the finish whatever row batten is at.
- The `[run watch]` passage of `contracts/orchrole/orch-role.md` now says a `landed` line reports a landing and is no stop,
  so the receiver does not open an investigation for it.

## Tests

`TestRunWatch` in `internal/dobbyengine/runwatch_test.go`:

- `ANormalLandingPostsOnlyItsLandedLine` moves a run through `landing` at Land and Worktree-Teardown to `landed` and expects the one landed line.
- `AHaltedLandingPostsItsLine` halts a run at Land over a done child and expects its line.
- `AChildDoneIsNoStopAndACancellingRunIsOne` (renamed) and `StopsTellsOnlyTheStops` no longer expect a line for the child's finish.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
