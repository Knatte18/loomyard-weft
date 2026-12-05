# Render digest.md, report wakes and slow settles, add a note skip flag

The hub's event record is JSON lines the operator never reads, and `lym report digest` prints every event.
This change gives the operator one short file to read after a night away,
gives the orch counts of what woke it against what was batched, and stops triage at full from reassessing the same note.

## What changes

- `digest.md` is rendered in the Bolt root from `hub-events.jsonl`, beside `README.md`.
  It holds the last 24 hours before the record's newest event, newest first, grouped by entry, important events only, each with its actor and why.
  `hubevents.Recorder` renders it on every append and the `hubevents` replayer renders it on replay of another machine's lines.
  Both commit it with the record.
  The file is a function of the record alone, so two machines holding the same record render the same file.
  A commit's own `digest.md` is never applied on replay.
  A digest that does not write is logged and fails no caller.
- `hubevents.Important` decides which events are important, from an event's kind, class and actor, so no writer sets it.
  Always important: events of class `lym-settle`, knock-off posts, landings and run starts.
  Never important, unless the event's class is `lym-settle`: chases, run notices, report flushes, Slack posts,
  config changes, replay losses and the intake agent's start and end.
  Any other kind is important when its actor is the operator, the orch, the arbiter, the tackler or the piecer.
- `lym report digest` counts, per event class, the events that woke the orch, the batched events, and how many batched events a report flush named.
  It reads the `class` and `delivery` fields, which older lines lack and are read as before.
  The dobby's flush event now names the ids it reported.
  The flag `--important` shows only important events; the delivery counts still cover the whole span.
  Each event carries its actor, so the actor of each `lym-settle` event shows.
- `lym report convergence` adds an `orch_settles` list: per stop class, the stops handed back to the orch and later settled,
  how many took longer than `beam.halt_chase_min` (read in the prime worktree), and the median settle time.
- A note carries a `triage_skip` reason, set or cleared through `lym board upsert` by any session.
  Only a note holds it; `lym board list` carries it and its `--text` form shows it.
- Triage at full leaves a note with a `triage_skip` out of the dobby's batch, and covers bug, enhancement and feature notes whatever `beam.triage_types` names.
  Below full, triage covers what `beam.triage_types` names, as before.
- The orch role files, `README.md`, `docs/overview.md` and `pattern/PATTERN-hub-events.md` describe the above.

## Design decisions

- Whether triage widens is decided by `stopclass.Decide` on the `ActionDarnFromTriage` row, so no Go outside `internal/stopclass` compares a level.
- The skip flag is stored on the note as `triage_skip`; `normalizeTask` trims it and clears it on any entry that is not a note.
- The importance mark is derived at read and render time and stored nowhere, so changing the rule changes old lines too.
- `boardengine`'s brief-task code moved out of `store.go` into `brieftask.go` to carry the new field; behavior is unchanged.

## Tests

- `internal/reportengine/weeks_test.go` covers the orch-settled stops, the over-chase count and the median per stop class.
- `internal/reportengine/digest_test.go` covers a span where one landing woke the orch and one was batched,
  counting one wake and one batched line in class `landing`.
- `internal/dobbyengine/intake_test.go` covers triage at full:
  a note with a skip flag stays out of the batch, and an enhancement note and a feature note come in.

## To check by hand

- The orch's role files word the skip flag and `digest.md`, in `contracts/orchrole/orch-role.md` and `contracts/orchrole/role-triage.md`.
- The triage wording at full says that bug, enhancement and feature notes are covered, in `README.md`, `docs/overview.md`, `internal/beamcli/doc.go` and the orch role files.
- `pattern/PATTERN-hub-events.md` names `digest.md` in its background.
- No run of the real flow was made: read a `digest.md` rendered in a live Bolt after a few events, and a replay of another machine's lines.

## Merge danger

**Door:** one-way
**Blast radius:** board
