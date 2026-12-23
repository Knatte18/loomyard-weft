# Keep landing runs from merging and gating again without need

Four defects in `internal/landingshed` made runs in the landing queue repeat work or report the wrong commit.

**Runs that can only land alone now wait behind the queued runs.**
A landing that merges or drops a pull request, and a run holding a fixer change no gate pass judged,
used to land ahead of the runs already queued, and each of those then had to merge and gate again.
Such a run now frees the parent lock and waits for the runs queued at that moment, then takes the lock at the front.
A landing queue that cannot be read now ends the call in an error, where the run used to land alone.

**A farm outage no longer costs a run its place.**
A landing gate under the parent lock that fails with no failed run is run again with the lock held, until a call judges code.
The wait before each call doubles from 2 to 15 minutes, and the orchestrator gets one notice at the first.

**A run reports its own landing commit.**
When a task committed after a merge-in, the next merge-in could keep a task tip that already held the run's own landing.
The landing was then rejected as an earlier run's, and the parent's head was reported in its place.
The landing record now also keeps the first such tip, in the optional field `first_tip`.

**A moved parent is merged before a fixer works.**
When a landing gate fails and the parent has moved since the gated merge, the run merges the parent and gates again.
This happens before a fixer session starts and in place of a fixer's next turn.

## Design decisions

- The lone landings wait rather than join a batch, since a batch lands as one chain of local commits
  and a pull request merges on GitHub.
- A waiting run's queue entry has the outcome `failed`, so two such runs never wait for each other.
- A run waits so once per process and once more after each fixer session, never for a run that joins later.
  The wait gives up when the parent lock has stayed free for `landing.batch_wait_min` plus two minutes.
- A run whose outcome is `conflict`, or `failed` with no fixer change, still lands alone without that wait.
- The parent lock is held through an outage on purpose: nothing else lands on that parent until the farm answers or the run is stopped.
- The gate after a fixer's own turn still halts when it fails with no failed run.
- A moved parent is merged at most twice in a row before the fixer gets the failure, and this spends no fixer attempt.
  An entry with no attempt left halts as before, without that merge.

## Check by hand

The tests of this change have been compiled and vetted, not run.
No real farm outage and no real pull-request landing beside queued runs was tried.

## Tests

One new top-level test, `TestFinalize_WaitsBehindQueuedRunsBeforeItLandsAlone`, covers the wait behind queued runs.
The other cases are rows and subtests of existing tests.

## Merge danger

**Door:** two-way
**Blast radius:** landing
