# Finalize: land queued runs in batches behind one verify run

Runs at Finalize that wait on the same parent branch now join a landing queue.
The run that takes the parent lock can land up to `landing.batch_max` of them (default 4) together.
A batch of two or more that passes is verified once, and the parent's new head is the commit that was verified.

Before this change each run verified its merged tree with no lock held,
and any other landing on the parent made that result stale.
Those repeated runs also competed with the lock holder for verify slots.

## What changes

- Finalize still merges the parent into the task branch with no lock held, but runs no verify there.
  It then writes a queue entry and waits for the parent lock.
  A run whose landing is known to need GitHub, or where that cannot be read, writes no entry.
- For a batch of two or more, the lock holder builds one landing commit per member,
  each with that run's message and `Lym-Landing` trailer.
  It verifies the last one in its own task worktree, checked out detached,
  and fast-forwards the parent only if the parent's head has not moved.
- A failed batch is bisected under the same lock.
  The runs before the culprit land, the culprit goes on to its own fixer, and the runs after it stay queued.
- A batch of one, a pull-request landing, a run holding a fixer change
  and a run marked `failed` or `conflict` land alone.
- `landing.batch_max` is new; a value below 1 reads as 1, which makes every run land alone.
- `landing.finalize_lost_races` is removed along with the unlocked verify and the lost-race loop.
  It is a retired key: the local and machine layers refuse it,
  and a default or worktree layer that still sets it gets the unknown-key warning.

## Design decisions

- **The queue is a cache** (`internal/landingqueue`): one entry per run and at most one move mark per parent branch,
  under the hub's never-tracked `.lym`.
  There is no daemon.
  The parent branch, not the queue, decides whether a run's work landed.
- **The chain is built without a worktree**, with `git merge-tree` and the new `gitrepo.WriteCommitTree`.
  A run that conflicts with the chain is marked `conflict` and left out;
  one whose work the chain already holds is left out with no mark.
- **Other members are judged by reads only** before the move.
  The leader takes no hand-over, fast-forward or pull-request action for them;
  a member that would need one, or that paused or moved, is left out and the chain is rebuilt.
  After `landing.batch_max` rebuilds the leader lands alone.
- **The leader records every member's landing.**
  It writes a move mark before the fast-forward and the push-ledger landings right after it.
  If it dies in between, the next taker of the parent lock, a run or a verb such as `lym fabric anchor`,
  writes what is owed.
- **The detached worktree is marked.**
  While the marker stands, task-head reads use the task branch, the code side is not pushed,
  origin reconcile moves no code branch there and `DropLocal` leaves the pair whole.
  A resume restores a clean detached worktree before any row runs;
  a dirty or unmarked one blocks with the way forward.
- **The batch verifies with the leader's configuration**, so a run-level override on the leader covers every member.
- **A batch only logs flaky failures.**
  A failure of the batch verify that the rerun did not repeat is logged at Warn with the chain commit.
  No landing commit of the batch lists it, unlike a run's own verify, whose landing commit does.
- **Blame is by prefix.**
  A failure that only two runs together produce is blamed on the later one.
  A failure from ungated upstream commits, a timeout or a build break can be blamed on a run that did not cause it.
  The blamed run then verifies alone, so nothing lands unverified.
- The glossary gains `landing queue`, and `PATTERN-landing` and the `landingshed` package doc describe the queue.
  The landing section of the orchestrator role file and the recipe comments are updated to match.

## To check by hand

- `internal/loomcli/finalize_queue_integration_test.go`: the rows that need an agent session turn
  use the standing fakes (`shedfake.MergeShuttle` and fixer-seat fakes).
  This is an exception to `PATTERN-test-stand-ins`, taken because no recorded session stand-in exists.
  Check that the description of each test running such a turn names the exception.
- Same file: check for hand-written stand-ins for repository modules, which `PATTERN-test-stand-ins` forbids.
  The pull-request rows still replace `PullRequest.Origin` with a closure (`githubOrigin`).
- `Store.Backstop` in `internal/landingqueue/queue.go`: an entry that rejoined with new commits
  after its leader died must get its ledger landing but not be marked `landed`.
- `TestFinalizeQueue_LandsABatch` and neighbouring tests, batch membership and outcome routing:
  check that the rows cover conflicted and held members, a chain shorter than two,
  merge-in true merges, the pull-request resolver and a failed member read.
- Same tests, safety stops: check that the rows cover a failed restore after the batch verify,
  the owner checks and lock re-read before the move, a conflict session needed under the lock
  and the front-of-queue retake.
- `contracts/orchrole/role-landing-halts.md`: it described the removed lock-free flow;
  check that the rewritten text matches Finalize.
- `internal/landingshed`, before a fixer or fix review frees the lock (`keepOutOfBatches`):
  confirm that no other leader can batch the run while its session works.

## Merge danger

**Door:** one-way
**Blast radius:** landing

A fault in batching could put wrong or unverified commits on a parent branch and push them,
which reverting this change does not undo.
