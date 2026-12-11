# Refuse a creel post whose claimed sender does not match its peer

A tented session can connect to every hub's creel socket, and it can rewrite its worktree's reed state.
It could therefore post under another strand's name, or strip its own strand from reed's state and sign as a program.
The creel daemon now checks the pane of such a peer against the strand identity records, which lie under the per-user state directory where no tent writes.
It refuses a peer that reed's state and the records place differently.

## What changes

`creelengine.daemon.resolve` runs a placement check after it judges whether the sender is tented.
The check applies to:

- a tented sender;
- a program or EXTERNAL sender that reed's state finds in no strand pane, while the hub's tenting switch is on or cannot be read.

The check walks the peer's process ancestry for a pane that a record binds, and compares the strand of that record with the strand reed's state gives the same pane.
The peer passes when they agree, and when neither places it in any pane.
It is refused in three cases:

- reed's state gives its pane to another strand than the records do;
- reed's state lists no strand in a pane the records bind;
- no record binds the pane that reed's state gives a strand.

The last refusal names removing the strand and adding it anew as the way forward, since only the add writes its record.
A refusal also follows when the records cannot be read, so an unreadable record never lets a tented peer through.

The refusal covers every verb `resolve` serves except deliver, confirm and the broker's, reads of the sender's own inbox included.
A tented strand with no identity record reads no mail until it has one.

## Design decisions

- `creelengine.Tenting` gains `PlacedPanes`, so the check reads the records through the same seam as the other tenting reads.
  `hubTenting.PlacedPanes` in `internal/creelcli/tenting.go` lists the live panes of the hub's reed server through the prime's reed engine.
  It pairs each pane with the strand of every record that binds the same pane id and pid.
- A daemon built with no `Tenting` checks nobody, as for the other tenting reads.
- The ancestry walk of `paneOfPeer` is factored out as `firstAncestor`, and the new check reuses it, so both read a peer's pane the same way.
- A sender in a pane reed's state names is judged by that strand's launch record and is not placement-checked when it is untented.
  This holds for a strand claim as well as for a program or EXTERNAL claim.
  `creelengine/doc.go` and the `placementChecked` comment word it for the untented strand only, which understates it.

## Tests

- `TestDaemon_TentedSenderMail` posts from a tented session under another strand's name, and from a program claim in a pane reed's state no longer lists, and expects each refusal with nothing journaled.
  It also covers an untented orch with no record, which is delivered, and unreadable records, which are refused.
  It now reads the journal from the store after the daemon stops, since a refused sender cannot read the log through the daemon.
- `TestResolveSender/TentedPeerIsPlacedByTheIdentityRecords` covers `checkTentedPlacement` case by case.
- `TestPlacedPanes_PairsARecordWithTheLivePaneOfItsIDAndPID` covers the pairing in `internal/creelcli`.

Nothing was run by hand beyond these tests.

## To check by hand

- `placementChecked` in `internal/creelengine/server.go`: an untented sender skips the placement check when it claims a strand, and when it is a program or EXTERNAL sender whose pane reed's state gives a strand.
  Both are judged by that strand's launch record.
  A tented session that rewrites reed's state so its pane shows an untented strand, with no identity record binding it, would then post on under a strand claim or a program claim.
  The record of an untented strand is not required.
  Decide whether that gap is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** creel
