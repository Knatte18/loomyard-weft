# Wait on another hub's entry or an operator step through depends_on

`depends_on` used to name only entries of the hub's own board.
An entry that waited on another hub's work could say so only in its body,
so the After column, `lym board list --text` and the dobby's start order showed no wait.
Steps only the operator can take had no place on the board at all.

## What changes

**Dependencies on another hub's entry.**
`depends_on` takes `<hub shortname>:<slug>`, such as `ten:standing-approval`.
The slug is what is stored, since a handle changes when a note is promoted.

- A write that adds such a dependency is refused when the reference is malformed
  or the hub is not one `lym creel hubs` lists.
  Only newly added references are judged, so an entry keeps taking writes after a hub goes away.
  A slug may no longer hold a colon, so no own-board dependency reads as a foreign one.
- `board.json` records under `foreign_waits` each waited-on entry's handle and state: open, done or gone.
  Done sticks once seen, so a later prune keeps the wait ended.
  The exception is a plain project with no done status, which is open again while a member filed under it later is not done.
  An entry gone without being seen done keeps the wait.
  A board that does not read keeps the last handle and state, and the wait is marked unread.
- Every reader that decides a start or a park counts the wait as open until the record holds the entry done.
- The After cells, the viewer's waits and the listing's new `after` field name the entry as `ten:T3`.
  They add `(gone)` or `(unread)`, and use the slug only while no read has found the entry.
- At its start step each dobby rereads the waits of the open entries it drives,
  from each hub's Bolt checkout, and writes nothing to that hub.
  It posts the orch one line when a waited-on entry lands, and one when it is gone unseen done.

**Operator steps.**
A built-in note type `user`, handle letter `U`, names one step only the operator can take.
Every board's type vocabulary has it.
A write that makes it a task or a project is refused, so it never runs and is never promoted.
Unlike a dependency on any other note, one on an operator step is met once the note is closed done.
Its README section, "Operator steps", leads the note sections.

The orch role and the board policy say to name another hub's entry in `depends_on`,
and to file an operator step as a `user` note that the waiting entry depends on.

## Design decisions

- The handle and state are tracked in `board.json`, since they decide whether an entry starts.
  `.lym/foreign-waits.json` beside the board holds only the unread marks and the owed render.
  A fresh machine or a lost `.lym` therefore keeps an entry seen done as done.
- Each dobby refreshes only the references its own entries name, so it leaves every other reference as stored.
  A reference that entries of two dobbies share is written by both, and the later write replaces the earlier one.
- A board whose `board.yaml` lists another type label starting with U now fails to load, as one starting with S already does.
- To stay under the line-count ratchet, `findCycle` moved to `dependency.go`, the After cell helpers to `aftercell.go`,
  and the reads of the retired entry keys from `store.go` to `legacybeam.go`.

## To check

- A hub on another machine is not read from its Bolt repository's origin;
  `readHubBoard` in `internal/battencli/foreignwaits.go` reads only hubs this machine has recorded.
  The write judges the hub on the writing machine (`internal/boardcli/foreignhub.go`),
  while the read runs on the machine whose dobby drives the waiting entry.
  Where that machine lacks the hub, the wait shows `(unread)` and the entry does not start
  until a machine that has the hub records the awaited entry as done.
  Such a machine reads it only when its own dobby drives an open entry waiting on it, so the wait can last indefinitely.
  The read is left unbuilt as too rare a case.

## Merge danger

**Door:** one-way
**Blast radius:** board

`board.json` can now hold `<hub>:<slug>` in `depends_on`, and other machines' binaries read that file.
An older binary reads such a dependency as a pruned slug, so it counts the wait as met and may start the task.
That binary also refuses a write that validates the entry, naming the reference as a dangling dependency.
