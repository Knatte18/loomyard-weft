# Bound the key files that unlearned callers can leave

Behind a Windows port proxy every connection comes from the host's address,
so any process that reaches the port and completed a proof could leave one key file for each machine name it gave,
without limit.
Only the keys that no connection had proved were capped.

A key that discovery makes now stays marked until the peer record takes its machine in,
also after a connection has proved it.
A mark says whether a connection has proved the key.
A machine keeps at most 256 marked keys of each kind, and past that removes the key of the oldest such mark.
A key for a machine in the record is never removed to make room.
The bound holds for every machine discovery makes keys on, with or without the proxy.

## Design decisions

- Proved and unproved keys are bounded apart,
  so callers that prove nothing cannot push out a proved key.
- Many callers can still push out the key of a machine not yet learned.
  For a proved key they have to complete a proof.
  For an unproved one, such as the key a joining machine has only asked for, they need not.
  A machine that recorded the removed key then refuses this one until its operator forgets this machine there.
- A refused caller's key loses its mark, and so is never removed, when an entry or a block of the record holds its name.
- A key file that cannot be removed keeps its mark, the next oldest goes in its place, and the error is returned.
- Key files that proving callers left before this change carry no mark.
  They stay and are not counted.

## What an unknown caller is told

The answering greeting is unchanged, because it cannot be cut without breaking a join.
A joining machine asks before either side has learned the other,
and behind the proxy it looks like any other unknown caller.
It needs the machine's name and this machine's key for it,
and a join on a machine that trusts no release key pins the one the answers name.
Only a caller that asks reads the release key from the greeting,
but leaving it out of other answers would hide nothing, since any caller can ask.

`docs/security.md` and `pattern/PATTERN-peer-join.md` now state what is left of the risk.

The farm server integration test `TestAFarmUsersServerFollowsTheReleaseItsOwnMachineHolds` also changes:
it now waits for a later sync after deploying the failing release, before it restores the farm role,
so that a sync already under way cannot offer the earlier release.

## To check

- This change fixes a deadlock: `copyPeerKey` took the key's lock before the pending store's lock,
  and `DiscoveryKey` takes them the other way round.
  `copyPeerKey` in `lymnet/peerengine/pending.go` now takes the store's lock first; check that order,
  since no test forces the interleaving.
- No test covers a key file that cannot be removed (`dropMarkedPastCap`),
  or a key being made while its machine is taken into the record (`keepPeerKey`).

## Merge danger

**Door:** one-way
**Blast radius:** peering

A revert does not bring back a key file that the new bound has removed.
