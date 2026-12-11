# Run watch: tell no halted stop over a child that resumed

The run watch posted stop lines such as `halted; batten running at Run-Shed; child running at Code-Bouncer` for runs that were running.
Each line woke the orchestrating session for a stop that was not there.

## Cause

`dobbyRunViews` in `internal/battencli/dobbyreads.go` derives a run's state from the child's status file,
then reads that file's modification time several reads later, after the owner, pause, owed-push and code-tip reads.
At Code-Bouncer the child writes `awaiting` and its arbiter resumes it to `running` moments later.
When the resume fell between the two reads,
the listing carried a state derived from `awaiting` (halted) together with the modification time of the `running` status.
The watch reads the child itself and accepts that read when its time matches the listing's.
It then saw a running child under a halted state,
and `watchStop` took a derived halted as a stop on its own.
The arbiter-hold check asks only about a halted child, so it held nothing back.

## Change

- The listing reads the child status's modification time before it derives the state.
  A write between the two now dates the child after the listing,
  which the watch already treats as a child to read on the next tick.
- `watchStop` takes a derived halted as a stop only while the child is not read.
  Halted derives from the child's state alone, and a child the watch reads covers that stop itself,
  through a child state other than running or done.
  With no child status, a derived halted still counts as a stop.

The `RunView.ChildStatusModified` field doc and the run watch section of the `dobbyengine` package doc say so.

## Design decisions

- The fix covers both ends.
  With the reorder alone, a child that blocks between the time read and the derivation yields a halted state
  while the watch keeps the last tick's running child, so it tells the stop with the wrong child and again on the next tick.
  With the `watchStop` change alone, a running state derived just before the child blocked is paired with the blocked child,
  and the stop is told a second time once the state catches up.
- The reorder has no test of its own: the race needs a write between two file reads inside one listing pass, which no seam reaches.
  The watch's rows in `TestRunWatch` pin the behavior a reader sees.

## Tests

`TestRunWatch` gains two rows:

- `AHaltedStateOverAChildThatResumedIsNoStop`: a listing whose state reads halted over a child read running posts no line.
  It fails on the old `watchStop`.
- `AHaltedStateWithNoChildStatusIsAStop`: a halted state with no child status still posts its line.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
