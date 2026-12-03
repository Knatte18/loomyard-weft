# Record board writes, intake closes and replay losses as hub events

The hub gains one event record that every machine sees.
It is `_lym/events/hub-events.jsonl` in the Bolt checkout, written by the new package `internal/hubevents`.
Each line is one JSON object: the time in UTC, a unique id, the machine, the actor, the entry's handle and slug when there is one, the kind, what was done and why.
A reader keeps the keys it does not know.

## Writing a line

- `Recorder.AppendHeld` serves a caller that already holds the board's write lock.
  `Recorder.Append` takes that lock itself, waiting at most five seconds.
- Both stamp the time under the lock, write the line and commit the record file alone before the lock is released.
  The commit goes through the new `Bolt.CommitPathsHeld`, which commits given paths for a holder of the board write lock and takes no lock of its own.
- The append then starts the board's pusher, so no verb waits for a push.
- With `BOARD_SKIP_GIT` set, the line is written and nothing is committed.
- An append that finds a line more than a day past `report.event_retention_days` drops every line past the bound in the same write.
  That key is new, hub-wide and cross-pair, defaults to 14, and refuses values below 1.
- A failed append is logged and never fails the verb that made the event.

## Replaying the record

`hubevents.Replayer` is registered beside the board's replayer, both in `cmd/lym` and in `boardkit.InstallReplay`.
A diverged commit of the record therefore replays by entry.
The replay merges by line id: origin's lines, plus the commit's added lines, less the lines the commit pruned, ordered by time and then by id.

## What records an event

- **Board writes.**
  The board's write section appends one `board-write` event for each write that changes an entry.
  It lists each entry created, renamed, removed or changed, and names the changed fields;
  status, kind, recipe, profile, project and handle are shown with their old and new values.
  An intake import is recorded as `intake-import`, naming the issue and whether it made a note or was folded into an entry.
  `SetRunStatus` and the pulled owner, registry and status writes outside the section record nothing.
- **The why.**
  Every writing `lym board` verb's payload takes an optional `why`, which the event keeps:
  upsert, upsert-batch, set-status, set-deps, remove, rename, queue, promote and merge.
- **Intake close.**
  `lym board intake close` records an `intake-close` event with the close's reason as the why.
- **Replay losses.**
  A Bolt replay that loses a local value to origin's, or refuses a local change, records one `replay-lost` or `replay-refused` event per change.
  `Mutations` now keeps those losses, and `TakeReplayLosses` hands each out once.
  `Bolt.Push` returns them beside its error, and `PushRecorded` keeps them in the record it is given, across every retry.
  The board's sync, `pushOwnerCommit`, each board caller of `PullThenCommitWritten`, the dobby's Bolt pull and the catch-up's Bolt pull append them.
  A failed push appends them before its error returns.
  The dobby's events carry the dobby's program name as actor.

## Callers changed

- `Bolt.Push` now returns `([]ReplayLoss, error)`.
  The config reconcile, hub forging and the board's replay tests were updated for it.
- `logReplay` became `reportReplay`, which also records the losses in the verb's mutation record.

## Tests

- `internal/hubevents/hubevents_test.go` (tier0) covers:
  - two writers, one holding the board's write lock;
  - pruning past the bound, with a line under a day past it kept;
  - an unknown key kept through a rewrite;
  - an append that waits out a held lock and writes nothing;
  - a by-line-id replay in time and id order, including the pruned lines and a second replay that is empty;
  - the line's JSON key order.
- `internal/boardengine/events_test.go` (tier0) checks that an upsert with a why records one event and that a run's status write records none.
- `internal/reportconfig/config_test.go` gains the new key's default, a hub value and a zero refused.

## Merge danger

**Door:** one-way
**Blast radius:** board

The record is a new tracked format in Bolt, which every machine's binary reads and replays.
Once lines are pushed, a revert leaves them on origin.
A build older than this change replays a commit of the record through the fallback it takes for any unclaimed Bolt path.
A fault in the board's write section or its pull and push paths would hit every board write.
