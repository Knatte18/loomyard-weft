# Record config, settling, dobby and Slack events; orch triages bug notes

The hub's event record now says who changed config, who settled a stop, what each dobby did and what was posted to Slack,
with a reason where the caller gives one.
Under full autonomy the orch can also turn bug notes into released darn tasks.

## What gets recorded

- **Config changes:** one event per changed key, with the old and new value, the layer and the actor.
  Written for `lym config` `--set`, `--unset` and editor saves,
  and for the files `hubreconcile`'s walk and reinterpretations rewrite, with `hubreconcile` as actor.
- **Settled stops:** `lym loom circling continue` and `accept`, `lym loom decision add` and `replace`, `lym loom resume`,
  `goto` under both `lym loom` and `lym batten`, `lym tender pause <slug> --hold` and the `resume <slug>` that lifts it,
  `lym batten cancel`, and the shed driver's own settle records.
- **`--why`:** the verbs above and `lym config` take it as an optional reason; `decision add` uses its `--rationale`.
  It is flattened to one line and changes nothing else a verb does.
- **Dobby:** run starts, noticed landings, halts, chases, severe posts, intake starts and conclusions, and triage lines.
- **Slack:** each creel post to `<shortname>:SLACK`,
  with the entry slug read from an opening `[operator] <kind> <slug>`.

## Orch and policy text

- `contracts/orchrole/role-autonomy.md` gains the rule for a `[dobby triage]` line from `<shortname>:DOBBY` under `full`:
  group the listed bug notes by package, merge a group of two or more (or one holding a due note) into a `darn` task,
  and release it.
  Notes needing more than darn `light` or `solid` stay notes.
  The rule is held by the role text alone; this change adds no guard in code.
- The same file asks for a why on every settling, board and config call made under autonomy,
  and its severe-halt scope-change class names triage as an exception to filing no tasks.
- The glossary adds **intake agent** and **event record** and widens **task**;
  `internal/heddleengine/board-policy.md` names the same exception.

## Design decisions

- Each event is written at the site that makes the change. `configengine` imports no `hubevents`,
  because `fabric` imports `configengine` and `hubevents` builds on `fabric`.
- Recording goes through the new `boardengine.RecordEvents`; a failed append is logged and never fails the caller.
- `hubreconcile` records after its write lands, since the board write lock is held during the hub-wide write.
- `sheddriver` gets a `RecordSettlement` seam and imports no event package.
- A halt is recorded once: the dobby stores its key in the new `RunState.HaltEvent` before writing the event,
  so an append that then fails is not retried.
- A chase that finds no orch strand still counts as sent under `full`, but records no chase event.
- Not every config writer records. Among those that write no event are `lym config reconcile --apply`,
  `lym fabric reconcile`'s hub-wide config write, `lym batten`'s writing and removal of a task worktree's local config files
  when it seeds a run, the hardening and gate-pairing writes, the Claude account migration and the pawl's `beam` unset.
- Values from the machine and local layers, whose files are never committed, now appear in the event record,
  which is committed to Bolt and pushed.

Also included: `creel` on Linux now treats a peer whose pidfd request returns `EINVAL` as already exited,
instead of failing to read the peer.

## Tests

`TestHubEvents_WritingVerbsRecordOneEventEach` in `internal/loomcli/hubevents_integration_test.go`
runs a built `lym` over a real hub pair:
a `board upsert` with a `why`, a `config --set` and a `loom decision add` each record one event
with its actor and why, the upsert's and the decision's naming their entry,
and a run's own status write records none.

## To check by hand

- `internal/creelengine/slackpost.go`, `openingSlug`: it trims a colon ending the slug word,
  as the orch's `held <slug>:`, `split ready <slug>:`, `merge ready <slug>:` and keyless `severe halt <slug>:` lines carry one.
  `TestOpeningSlug` covers these forms; confirm no sent form is missed.
- `internal/hubreconcile/events.go`, `snapshotAnchors`, and `walk.go`, `reconcileWorktree`:
  `snapshotConfig` captures the local override files under the anchor's `.lym/config`,
  so a walk's rewrite of one should record an event in the local layer.
  This change adds no test of that.
- `internal/creelengine/peer_linux.go`, `readPeer`: the `EINVAL` handling is unrelated to the rest of this change
  and its commit states no root cause; decide that it belongs in this merge.

## Merge danger

**Door:** one-way
**Blast radius:** board
