# Run watch tells a normal landing in one line

At `beam.run_watch: stops`, the default, the run watch counted a child whose run is done as a stop.
A normal landing therefore posted two `[run watch]` lines: one when the child finished and the run went to `landing`,
and one at `landed`.
Neither asks for any action, and each wakes the session that receives it.

`watchStop` in `internal/dobbyengine/runwatch.go` no longer counts a child state of `done` as a stop.
A normal landing now posts no line while it is landing and one at `landed`,
so an unattended receiver still hears of each landing.
As before, that line is not posted when `beam.land_notice` is on, since the landing notice reports the landing.

Other stops still post their line:

- a failed Land or Worktree-Teardown row leaves batten in a state other than running;
- a halt, a pause or a cancel sets a derived state the watch counts as a stop;
- a child state other than `running` or `done` is still a stop.

`beam.run_watch: rows` still tells every change, the child's finish included.

## Design decisions

- The rule is on the child's `done` state: the derived state `landing` was never a stop,
  and the line during a landing came from the finished child.
- The `[run watch]` passage of `contracts/orchrole/orch-role.md` now says a `landed` line reports a landing
  and is no stop, so the receiver does not treat it as one.
- Its After landing passage says which line reports a successful landing under `beam.run_watch` and `beam.land_notice`.

## Tests

`TestRunWatch` in `internal/dobbyengine/runwatch_test.go`:

- `ANormalLandingPostsOnlyItsLandedLine` moves a run through `landing` at Land and Worktree-Teardown to `landed`
  and expects the one landed line.
- `APausedLandingPostsItsLine` pauses a run at Land over a done child and expects its line.
- `AChildDoneIsNoStopAndACancellingRunIsOne` (renamed) and `StopsTellsOnlyTheStops` no longer expect a line
  for the child's finish.

## To check by hand

- A pause over a done child is a stop only through the derived state `paused`, since batten stays running at Land
  (`watchStop` in `internal/dobbyengine/runwatch.go`).
  Check that `APausedLandingPostsItsLine` in `internal/dobbyengine/runwatch_test.go` covers that case.

## Merge danger

**Door:** two-way
**Blast radius:** orch
