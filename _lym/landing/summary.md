# Refuse a tented creel sender whose pane its identity record contradicts

creel's daemon placed a sender on Linux by walking the peer's process ancestry (SO_PEERCRED) to a live strand's pane process.
It read the strand names and pane bindings from each worktree's reed state, `reed.json`.
A session confined by tenter can write that file, since it lives in the session's own worktree.
Such a session could rename its own strand to another strand's name, an orch's included, or map that strand's GUID onto its own pane.
The daemon then signed its mail with the other strand's name.
tenter cannot stop this, because a tented session is granted connect on the hub's creel socket by design.

The daemon now checks a tented sender's pane against reed's strand identity records as well.
They lie under the per-user state directory, where no tent writes, and bind each strand to its pane by pane id and pane pid.
A request from a tented sender is refused, nothing done, when:

- reed's state gives the sender's pane another strand than the records do;
- reed's state lists no strand in a pane the records bind, so the session stripped its own entry to pass as EXTERNAL;
- no record binds the pane reed's state gives a strand;
- the records cannot be read.

A tented peer that neither source places in any pane passes as before.

## Changes

- `internal/creelengine`: the `Tenting` seam gains `PlacedPanes`, the live panes of the hub's reed server that an identity record binds, each with its strand.
  `checkTentedPlacement` compares the strand reed's state gives the peer's pane with the strands the records give it.
  `resolve` runs that check for every sender judged tented.
  The ancestry walk moved into `firstAncestor`, which `paneOfPeer` and the new check share.
- `internal/creelcli`: `hubTenting.PlacedPanes` lists the server's panes through the prime's reed engine.
  It scans the identity records of that server's socket with `reedengine.ScanStrandIdentities`,
  and `placedPanes` pairs a record with a live pane only when both its pane id and its pid match.
- Package docs of both packages describe the placement.

## Design decisions

- The check covers tented senders only.
  An untented session can write the identity records itself, so the check would guard nothing there.
  Strands started before identity records were kept have none,
  and limiting the check to tented senders keeps those untented strands posting.
- A tented sender whose pane no record binds is refused, with the way forward to end the strand and start it again, which writes its record.
  This follows the strand broker, which refuses an unrecorded caller the same way.
- The placement reaches the daemon through the `Tenting` seam because only tented senders read it.
  A daemon with no seam judges every launch untented and so never runs the check.
- When several records bind one pane, the sender passes if any of them names the strand reed's state gives that pane.
  A stale binding left by a server rebirth therefore refuses no strand.

## Tests

- `TestDaemon_TentedSenderMail` has a row where a tented session posts under the orch's name from a pane whose record names another strand, and expects the refusal with nothing journaled.
  Another row expects the refusal when the records cannot be read.
  The existing rows' fake places the test process's pane by the same strand reed's state gives it.
  The test now reads the journal once the daemon has ended, since a refused sender is refused every verb.
- `TestResolveSender/TentedPeerIsPlacedByTheIdentityRecords` covers the check's corners: a renamed pane, a pane reed's state no longer lists, a pane no record binds, several records on one pane, and a peer in no pane.
- `TestPlacedPanes_PairsARecordWithTheLivePaneOfItsIDAndPID` pins that a record counts only when both pane id and pid match a live pane.

## Merge danger

**Door:** two-way
**Blast radius:** creel
