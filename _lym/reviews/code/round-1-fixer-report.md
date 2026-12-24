---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

## What changed

- **F1:** the hub's short name is now part of `farmKey`, `farmwire.PeerFarm`, `sendingHub`'s match, the warning key and the connection logs.
  The unverified fact: `Pairing.Hub` is set from `Hub.Name` (`lymnet/peerservice/hubfacts.go`), and the standing flow test's hubs set `Name`.
  `TestJoinedMachinesLinkAndNoOtherDoes` gained a second hub of one origin.
  Red-checked at tier 1 with `hub` dropped from the keeper's key: `APeerBlockedWhileLinked…` failed with "the farm end took no connection".
  The `PeerFarm` row of `TestDecodePairing/FieldNames` was red-checked with the tag changed to `hubx`: it failed on the field names.
  The hub-name match in `sendingHub` runs only when the farm side dials, and no test holds two hubs of one origin on that path.
- **F2:** the entries of the deleted loops are gone, and the keeper and the accept loop are listed.
  The entries for `farmserve/dial.go` (no such file) and the held forward in `farmserve/entry.go` (no such loop) were removed too.
- **F3, F11:** both pattern entries corrected as proposed.
- **F4:** the `Loosened-Check:` trailers are in commit `4317f1bc7`, one for each candidate the finding names.
- **F6:** `farmkeep.go` is in `unboundedWaitFiles`.
  Red-checked with `farmWaitFirst` at 500 ms: the guard failed on that line.
- **F7:** a link frame now wakes the keeper.
- **F8:** `State` asks for `NeedDaemonReload`, `Keep` reloads when it is set,
  and `OwnUserServer` no longer leaves swap to a unit that needs a reload.
  The unverified fact: the systemd stand-in replays recordings and ignores the property list.
  The four `show` recordings were taken anew from real units on this machine, by read-only queries.
  No test drives `NeedDaemonReload=yes`, since recording it takes changing a real unit's file.
- **F9:** `farmRequestBurst` is `5 * maxPeerPairings`.
- **F12, F13:** the comments are corrected, one more F13 line than the finding named included.

## Self-check

- fix-code-correctness, LOW, the unit start path trusts an unloaded limit: fixed (with the proposal lens's finding on it).
- fix-code-consistency, LOW, `farmchoice_test.go` still says "dial again": fixed.
- fix-code-consistency, LOW, recordings lack the new property and no test drives the reload: fixed for the recordings,
  with the missing test left as named under F8.
- fix-code-consistency, LOW, connection logs omit the hub: fixed.
- fix-proposal, MEDIUM, `OwnUserServer` ignores `NeedDaemonReload`: fixed as proposed, the first of its two choices.
- fix-proposal, LOW, recordings left behind: merged with the consistency finding above.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
