# Keep a running gate call when a poll follows an edit to the tree

A capped `lym gate test` call from an agent strand runs in a detached runner and answers `done: false` once the caller's keep-warm cap passes;
the caller then runs the same command again to poll.
Until now, the front of that poll compared HEAD's tree and the dirty paths with the run's `tree.json`,
and any difference made the run unjoinable.
So a poll that followed an edit to a tracked file superseded the running call, expired its lease and started the scope over.
Neither the `done: false` message nor the help said so.

## What changes

- A tree change alone no longer abandons a run.
  `gatecore.ChooseRun` now takes `RunFacts` (found, joinable, tree changed, restart) and has a new choice, `RunJoinChangedTree`:
  the front joins the run and renews its lease as before.
- The answer says the tree changed.
  A `done: false` answer for such a run carries `tree_changed: true`.
  Its message says the result will be for the tree the run started over, and that `--restart` abandons it.
  A replay of such a run prints a stderr line saying its result is for the tree it started over,
  and that running the same command again runs over the current tree.
  The run is marked delivered as usual, so that next call starts fresh.
- A new `--restart` flag on `lym gate test` and `lym gate card-verify` is the explicit request to abandon the key's run when the tree changed since it started,
  and to start a fresh one over the current tree.
  It is kept out of the call's words, so a restarting call hashes to the key of the run it abandons.
  A run over the current tree it joins, so a caller that polls again with `--restart` keeps the run its first call started.
- `joinable` in `internal/gatecli/detachfront.go` no longer compares trees: it keeps the lease, delivered, unreadable-tree, abandoned-exit and live-runner checks.
  The comparison moved to `joinState.treeChanged`, which still reports no change for a run in the `fixing` phase that has not ended.
- The help of both verbs, the package doc of `internal/gatecli` and `docs/overview.md` state the new behaviour.

## Design decisions

- The issue asked for one of two fixes: state the restart in the answer and help, or have the poll join the running call and abandon it only on an explicit request.
  This change does the second, since stating the behaviour would still have lost the run.
- An ended, undelivered run under a changed tree is joined and replayed too, with the tree line, rather than superseded:
  the caller asked for that call's result, and the line tells it to run again for the current tree.
- `--restart` leaves a run over the current tree alone because the going answer tells the caller to run the same command again:
  a flag that superseded every run would abandon the caller's own fresh run at each poll.
  A run over an unchanged tree gives the same result, and `--no-carry` already forces tiers to rerun.
- An unreadable tree still makes a run unjoinable, as before: a front that cannot read the tree cannot say whether it changed.
- `--restart` on an uncapped call (`--wait`, or no strand) is accepted and has no effect, since that call runs in-process and joins nothing.

## Tests

- `TestChooseRun` in `internal/gatecore/detach_test.go` gains rows for a changed tree, and for `--restart` over the current tree, over a changed tree and with no current run.
  The new `RunFacts` signature does not compile on the old code.
- `TestDecideGoing` and `TestDecideReplay` gain a changed-tree row each.
- `TestJoinable` now asserts `treeChanged` beside `joinable`: changed-tree rows are joinable and report the change,
  and an ended `fixing` run under changed paths reports it too.
- `TestFrontReplay_DeliveredMark` and `TestAnswerRunGoing_Envelope` gain a changed-tree row each.
- The front life-cycle flow test's tree step now checks that a call over changed dirty paths joins the held run with `tree_changed`,
  and that `--restart` then supersedes it and ends its runner and tier.

## Merge danger

**Door:** two-way
**Blast radius:** gate
