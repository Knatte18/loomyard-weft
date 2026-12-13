# Wait on another hub's entry or an operator step through depends_on

`depends_on` used to name only entries of the hub's own board.
An entry that waited on another hub's work could say so only in its body,
so the After column, `lym board list --text` and the dobby's start order showed no wait.
Steps only the operator can take had no place on the board at all.

## What changes

**Dependencies on another hub's entry.**
`depends_on` takes `<hub shortname>:<slug>`, such as `ten:standing-approval`.
The slug is what is stored, since a handle changes when a note is promoted.

- A write that adds such a dependency is refused unless the hub is one `lym creel hubs` lists
  (`Config.ForeignHub`, wired in `boardcli` to the machine record of hubs), or the reference is malformed.
  Only newly added references are judged, so an entry keeps taking writes after a hub goes away.
- A slug may no longer hold a colon, so no own-board dependency reads as a foreign one.
- `boardengine.ForeignRecord` holds what reads of those hubs' boards found of each waited-on entry:
  its last handle, its state (open, done or gone), and why the last read failed.
  It is a `.lym` cache beside the board, `foreign-waits.json`.
  `Refreshed` is the pure rule: done is sticky once seen, so a later prune keeps the wait ended.
  An entry gone without being seen done is `gone` and keeps the wait.
  A board that does not read keeps the last handle and state, marked unread.
- `Dependencies.WithForeign` judges such a dependency met only once the record holds it done;
  without a record every one counts as pending.
  Every reader that decides a start or a park takes the record:
  the dobby's task, run and slot reads, plan-ahead, and the account pick.
- The After cells, the viewer's waits and the listing's new `after` field name the entry as `ten:T3`, never by slug.
  They add `(gone)`, or `(unread)` with the last handle seen.
  `ComputeLayers` and `RenderOrder` take the record, and an open foreign wait weighs as a wait on a ready task.
- At its start step each dobby refreshes the record for the open entries it drives (`battencli.DobbyForeignWaits`).
  It reads each hub's board from that hub's Bolt checkout and writes nothing to that hub.
  When a handle or state changed, it renders the board files again.
  The dobby posts the orch one line when a waited-on entry lands, and one when it is gone unseen done.
  Each state is told once, remembered in the dobby's state record.

**Operator steps.**
A built-in note type `user`, handle letter `U`, names one step only the operator can take.
It is added to every board's type vocabulary, as `sketch` is.
A write that makes it a task or a project is refused, so it never runs and is never promoted.
Unlike a dependency on any other note, one on an operator step is met once the note is closed done.
Its README section, "Operator steps", leads the note sections.

The orch role and the board policy say to name another hub's entry in `depends_on`.
They also say to file an operator step as a `user` note that the waiting entry depends on,
instead of keeping the step in the orch note or the chat.

## Design decisions

- Only hubs on this machine are read.
  The decision asks both that only hubs `lym creel hubs` lists may be named, and that a hub on another machine is read from its Bolt origin.
  `lym creel hubs` lists only this machine's hubs, so the second case cannot arise under the first.
  The origin fetch is filed as a follow-up note, `foreign-wait-origin-read`.
- The record is a machine-local cache, not a tracked file in `board.json`.
  It can be rebuilt by reading the other boards again.
  If it is lost, every foreign wait reads as open until the next start step refreshes it.
  An entry seen done and then pruned before that refresh reads as gone: it keeps the wait and gets a line to the orch.
- An entry that no read has found yet has no handle, so it is shown by its slug, marked unread.
- The board server's writes build a board config without a hub list, so they refuse a new foreign dependency;
  `lym board set-deps` and `upsert` take it.
- A board whose `board.yaml` lists a type label starting with U now fails to load, as one starting with S already does.
  No hub on this machine lists one.
- To keep the files under their line-count ratchet, `findCycle` moved from `store.go` to `dependency.go`,
  and the After cell helpers moved from `render.go` to `aftercell.go`.
  The ratchet entries of `store.go`, `render.go` and `dobbydeps.go` are lowered to their new counts.

## Merge danger

**Door:** one-way
**Blast radius:** board

`board.json` can now hold `<hub>:<slug>` in `depends_on`, and other machines' binaries read that file.
An older binary reads such a dependency as a pruned slug, so it counts the wait as met and may start the task.
That binary also refuses a write that validates the entry, naming the reference as a dangling dependency.
