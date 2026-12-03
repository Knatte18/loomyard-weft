# Config, settling verbs, dobby and Slack posts record hub events

The hub's event record already held board writes, intake closes and replay losses.
It now also holds every config change, every call that settles a run's stop, the dobby's own acts, the shed driver's settlements and every post to the Slack relay.
Each event can carry a one-line why.
Under full autonomy the orch now turns bug notes the dobby lists into darn tasks and releases them itself.

## What changes

- `lym config` set, unset and editor save record one `config-change` event per changed key, at every layer.
  Each event holds the key's full name, its old and new value, the layer and the actor.
  A new optional `--why` flag sets the event's why.
  A write that is rolled back or aborted records nothing.
- The hubreconcile walk and its carries and renames record their own config rewrites, with `hubreconcile` as the actor.
- These verbs record one `settle` event, its text opening with the verb:
  `lym loom circling continue` and `accept`, `lym loom decision add` and `replace`, `lym loom resume`,
  `lym loom goto` and `lym batten goto`, `lym tender pause --hold` and the `lym tender resume` that lifts a hold, and `lym batten cancel`.
  Each takes an optional `--why`, except `decision add`, whose `--rationale` is its why.
- The prime's and each beam's dobby record these events under the dobby's program name:
  `run-start`, `landing`, `halt`, `chase`, `severe-post`, `intake-start`, `intake-conclusion` and `triage`.
  A halt is recorded once, with its settle stamp.
- The shed driver records each settle record it appends as a `settle` event, with the settler as the actor.
- A creel post to `<shortname>:SLACK` records a `slack-post` event holding the message's first line.
  When the message opens `[operator] severe halt|held|merge ready|split ready <slug>`, the event names that slug.
- `contracts/orchrole/role-autonomy.md` has two additions:
  - Full autonomy gains the triage rule for a `[dobby triage]` line from `<shortname>:DOBBY`.
    The orch groups the listed bug notes by package and folds each group of two or more, or a group with a due note, into one kept note.
    It promotes that note as a darn task, `light` for one note and `solid` for a bundle, then releases it, each write carrying a why.
  - A new section asks for a why on every settling, board and config call the orch makes under autonomy.
  Severe class 2 names the triage exception beside the merge task.
- The glossary gains **intake agent** and **event record**, and its **task** line names the orch's full-autonomy exception.
  The board policy's Tasks section names the same exception.

## Design decisions

- The new kinds are the block shared with the digest reader, byte for byte:
  `run-start`, `landing`, `halt`, `chase`, `severe-post`, `intake-start`, `intake-conclusion`, `triage`, `settle`, `config-change`, `slack-post`.
  Every stop-settling verb and every driver settlement writes `settle`, and the event's text names the verb or the driver action.
- `boardengine.RecordEvents` is the one append for callers outside the board.
  It waits a bounded time for the board's write lock, honours `BOARD_SKIP_GIT`, starts the board pusher, and never fails its caller.
- `hubevents.ConfigChangeDrafts` diffs a layer file's bytes from before and after a rewrite into one event per changed key.
  It does this through `configengine.ChangedKeys`, so `configengine` imports nothing of the event record.
- `lym config` and hubreconcile record after the commit returns, never inside the commit's closure, because that closure holds the board write lock an append takes.
- The dobby's config carries and renames run from hubreconcile, so hubreconcile records them.
  The dobby itself rewrites no config file.
- The dobby builds its drafts with an empty actor and hands them to the new `Deps.RecordEvents` seam.
  beamcli fills that seam and names the dobby's program as the actor.
  The halt's key is kept in `RunState.HaltEvent`, so a restart, or the second of the notice and severe readers, records nothing more.
- sheddriver still imports neither the board nor the event record.
  A new `Deps.RecordSettlement` seam receives each settle record once its file append has succeeded.
  `SettlementText` words the record, and the loom and batten driver wirings fill the seam.
- creelengine takes an event recorder through its options, and the creel daemon fills it.
- A why is stored as one line: every run of whitespace in it becomes one space.
- The goto event is chained onto the shared goto verb's admitted hook, so only a goto made at the command line records one.
- The live-strand refusal of `lym board intake start` is already pinned by `TestStart_RefusesWhileTheRecordNamesALiveStrand` in `internal/intakeagent`.
- Tests:
  - a dobbyengine tier0 table covers the run start, a once-only halt across a restart, the severe post, and the intake and triage events;
  - creelengine has a tier0 table for the Slack opening-words parser;
  - sheddriver's bounded-row settle test asserts one recorder call per appended record;
  - a loomcli tier1 test with a built `lym` runs a board upsert with a why, a config set with `--why` and `lym loom decision add`, and reads each one's event.
    It also checks that a run's row status write adds none.

## Merge danger

**Door:** one-way
**Blast radius:** board

The events are lines in the hub's event record, committed to Bolt and pushed to origin, and a revert does not remove them.
Every append takes the board's write lock with a bounded wait from verbs, the dobby, the creel daemon and the shed driver.
A defect there would slow or crowd those writers, but a failed append never fails its verb.
