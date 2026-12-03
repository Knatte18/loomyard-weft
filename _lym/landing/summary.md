# Record board writes and replay losses in a per-hub event record in Bolt

Each hub gets one rolling event record in Bolt, `_lym/events/hub-events.jsonl`, shared by all its machines.
Board writes, intake closes and Bolt replay losses are recorded there,
so what changed, who changed it and why can be read back, including local changes a replay did not apply.

## What changes

- A committed write through the board's write section that changes an entry appends one event with the actor and the net change.
  Replacing an entry's stored decision record counts as a change.
  An intake import names its issue and whether it became a new entry or was folded into one.
- `lym board upsert`, `upsert-batch`, `merge`, `set-status`, `set-deps`, `remove`, `promote`, `rename` and `queue`
  accept an optional `why` string in their payload, kept on the event.
- `lym board intake close` records an event with its reason as the why.
- Each local change that a replay loses or refuses becomes its own event, also when the push then fails.
  This covers a board sync, the pull-first writes outside the write section (such as owner, claim, status,
  `ahead_of`, registry, hold and adopt writes), `PullBolt`, the dobby's Bolt pull and the batten catch-up pull.
  Bolt pulls and pushes elsewhere, such as the hub-wide config commit's push, record no event.
- `SetRunStatus` and the pull-first writes outside the write section record no write event.
- New hub-wide config key `report.event_retention_days` (default 14, at least 1).

## Design decisions

- `internal/hubevents` is the record's sole parser and writer.
  A line holds UTC time, a unique id, machine, actor, entry handle and slug when there is one, kind, what and why.
  Unknown keys survive rewrites.
  `ReadSpan` is the reader; no verb calls it yet.
- The actor is the strand name, the dobby's program name for its Bolt pull, or `operator` when there is no strand.
- An append runs under the board's write lock: `Recorder.AppendHeld` for a caller that holds it,
  `Recorder.Append` with a wait of at most 5 seconds for everyone else.
  The time is stamped under the lock.
- The record file is committed alone through the new `Bolt.CommitPathsHeld`, which takes no lock.
  `CommitWritten` would wait on the caller's own hold, and `Commit` would stage the whole tree.
  An append pushes nothing itself and leaves its commit to the Bolt pusher.
  The exception is a board sync whose push replay lost or refused a change:
  it runs another pass that pushes those events' commit before it returns.
- A failed append is logged and never fails the verb.
  A failed commit leaves the line for the pusher's sync.
  With `BOARD_SKIP_GIT` the line is written and nothing is committed.
- Pruning starts only once a line is a day past the retention bound, and then drops every line past the bound.
- `hubevents.Replayer` merges a diverged record commit by line id: origin's lines, plus the added ones, less the pruned ones,
  ordered by time then id.
  It is registered beside the board's replayer in `cmd/lym` and `boardkit`.
- `Bolt.Push` now returns the lost and refused changes beside its error, accumulated over every replay its retries ran.
  `Mutations.TakeReplayLosses` hands each one out once, and `fabriclayout.ReplayFinding` gains a `Replayer` name.
- `PATTERN-hub-events` is added to `PATTERN.md`, held by review alone, and the record joins `PATTERN-sole-parsers`.
- `internal/hubevents` tests, run with git off, cover appends from two writers, one of them holding the board's write lock,
  pruning past the retention bound, an unknown key kept across a rewrite,
  and the replay of a diverged commit onto origin's file by line id in time order.

## Merge danger

**Door:** one-way
**Blast radius:** board

The record is a new file format committed to Bolt and pushed to origin, which a revert does not remove.
A machine still on an older build has no replayer for the file,
so it replays a diverged record commit the way it treats any unclaimed Bolt path.
The appends run inside the board's write section and its pull and push paths.
