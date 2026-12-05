# A rendered digest.md of important events, report counts of wakes and slow settles, and a skip flag on notes

`full-digest-skip` · Task · feature, report, board, dobby, docs · draft

Decision record: [Sketch](decision-full-digest-skip.md)

Depends on: [`full-wake-flush`](design-full-wake-flush.md)

Filed from the Sketch `full-autonomy-real-rules`.

Takes: D8 with its two added entries of 2026-12-05: lym report convergence's slow orch settles per stop class; lym report digest's wake and batched counts per class from the class and delivery fields, the actor of each lym-settle event, each flush's event naming its reported ids, and a flag showing important events alone; an importance mark derived in hubevents from an event's kind, class and actor, so no writer sets it; digest.md in the Bolt root rendered mechanically from hub-events.jsonl by the README render path, on every append and on replay, committed with the record, holding the last 24 hours newest first grouped by entry, important events only, each with actor and why. D10 with the operator's added entry on notes full autonomy skips: a board skip flag holding its reason, settable through lym board upsert; the dobby's triage batch at full leaves a flagged note out and takes enhancement and feature notes as well as bugs.
Delivers: The operator reads digest.md after a night away; the orch reads wake against batched counts and slow settles; triage at full never reassesses a flagged note.
Exports: the board note field for the skip flag and its reason, the upsert payload key that sets it, and the hubevents importance function the digest and digest.md share

The part changes these packages:

- internal/hubevents (about 80 changed lines)
- internal/boardengine (about 300 changed lines)
- internal/boardcli (about 60 changed lines)
- internal/reportengine (about 350 changed lines)
- internal/reportcli (about 60 changed lines)
- internal/dobbyengine (about 150 changed lines)
- docs (about 40 changed lines)
