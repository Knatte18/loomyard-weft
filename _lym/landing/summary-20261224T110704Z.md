# Let an action hold named tasks until it is done

An action on the board can now name tasks that must not land before its script has run.
This lets a deploy go out between two sets of changes with nobody watching for the right moment.

## What changes

- An action has a new field `holds`, a list of task slugs, set with `lym board upsert`.
  Its script must have the new setting `holds_landings: true` in `action.scripts`.
- The board refuses a new slug in `holds` that is no open task or that names a front task.
  It also refuses a hold that closes a cycle, where a held task would have to land before the action can start.
- A prune, a removal, a merge and a rename treat `holds` as they treat `depends_on`.
  The README, the hub view and the board page mark each held task on the action's row.
- A held run works as usual up to `Finalize` and waits there before its lock-free merge, with no lock held.
  Its board status shows the action's handle.
- `Finalize` reads the holds again under the parent lock, right before it moves the parent or merges the pull request.
  A hold found there takes the run's queue entry out, frees the lock and sends the run back to the wait.
- A batch leader leaves held runs out, both as it takes the batch and right before the move, and the batch wait skips them.
- A held run takes no run place, so the tasks the action waits on can start.
  The wait ends on a pause, and the stall checks and the review status name what holds the landing.
- `docs/overview.md` describes action scripts, holds and their bounds, with lym's own deploy as the example.
  It and the landing config template say when to use `landing.deploy` and when an action.
- `PATTERN-landing` states the rule.

## Design decisions

- The hold stands from the write that names the task until the action is done or removed, or the slug is taken off the list.
  A draft, parked or failed action holds too.
- `internal/landingshed` still reads no board.
  The holds reach it through `HoldDeps`, which `internal/loomcli/landinghold.go` wires.
- A board that does not read holds the landing and is read again; it never lets a run through.
- A run whose work the parent already holds has nothing left to land, so it is not held.
- A change of an action's `script` while holds stand is checked against `holds_landings` too.
- When a held run already has a queue entry with no outcome, that entry gets the outcome `failed` while the run waits,
  so no leader takes it.
- A run sent back after it held the lock queues again at the front.
- The timing report has no kind of its own for this wait: it counts as `Finalize`'s own time.

## Bounds

- A hold written after the read under the lock does not stop that landing.
- No hold stops a pull request that the operator merges on GitHub.
- A held task whose parent is a beam on another machine is held once that machine has pulled the board.

## Before the first action with holds

Update lym on every machine of the hub, and let every driver started before that end, or restart it.
An older lym does not see the holds, and as a batch leader it can land a held run.

## Tests

`TestFinalize_AHeldRunWaitsOutsideTheQueueUntilTheHoldEnds` is a new top-level test,
since no existing one covered a wait before the landing queue.
It covers a hold that stands from the start, an unreadable board,
a hold written during the wait for the parent lock and one written after the gate.
The other cases are rows or assertions of existing tests.
`TestFinalize_LockRecheckAndLanding` now holds its lost-lock cases and its paused waits in two tables, with every old case kept.

No test covers a hold that appears between a batch's gate and its move, which `landPrefix` checks.
The code was compiled and vetted, but the tests were not run for this description.
A real action holding a real run has not been tried; check that by hand on a sandbox hub.

## Merge danger

**Door:** one-way
**Blast radius:** landings
