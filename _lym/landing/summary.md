# Link farm machines as peers approved on both sides

A hub's tier runs now leave its machine only for a peer: a machine that this one approved and that approved it back.
Before, pairing a hub with a farm was enough, and a farm server took any hub that paired with it.
Each machine now states which hubs it runs work for from each peer, and how many slots that peer may take.

**Existing farms stop taking runs when this lands.**
A paired hub runs its tiers on its own machine until both machines approve each other.
The farm server also needs `/var/lib/lymfarm-policy`, and nothing in this change creates it.
The messages name a "peer setup script" as the step that does, but that script is not built yet.
Until it is, the operator has to create the directory by hand on the farm machine,
owned by their own user and readable by the farm user, and then run a `lym peer` verb that changes the record.
Without it `lym peer` records the change in the peer record alone, and the farm grants no lease.

## What changes

- **`lym peer`** has `offer`, `approve`, `revoke`, `list` and `serve on|off`.
  `offer` prints a token of public data that the other machine passes to `approve`.
  `approve` refuses a token whose trusted release key differs from this machine's.
- **`approve` and `serve on`** refuse inside a tent and under a lym strand name, and a new shell guard row denies them to agents.
  `offer`, `list`, `revoke` and `serve off` grant nothing and stay open.
- **`gate.farm.peers`** lists the peers a hub's runs may go to, in preference order, with a machine override.
  A `gate.farm.ssh` that exactly one peer matches by user, host and port counts as the first of them.
  A hub with no chosen peer runs here and names the cause and the way forward.
- **The farm server** reads the policy at every lease and on a recheck.
  It refuses when serving is off, the peer is not approved or the hub's origin is not accepted,
  and it holds each peer to its slot cap.
  The queue report lists the peer's own holders and requests, the slots it can take and any refusal,
  plus the farm-wide hold on new runs.
- **Pairing** a hub with one farm machine no longer drops it from the others.

## Design decisions

- The peer record is machine-wide, under the per-user state directory, and the peer keys sit in the credential directory.
  Tents get read access to the record, not the keys, and the module requires `tenter` v0.9.0 for that grant.
- A farm-user server reads a separate policy file, since the record lies under the operator's state directory.
- `gate.farm.ssh` keeps its meaning, so no config is reinterpreted.
- Pairings now name the sender, its name for the farm and the hub's origin.
  Stores and pairings on the farm are keyed by peer and hub.
  Credentials in an http or https origin are stripped before it is sent or recorded.
- The farm protocol version goes from 14 to 15.

## Not enforced yet

- Nothing installs a forced command on a peer's SSH login.
  A pairing's peer name is therefore the sender's own claim,
  although `lym peer revoke` and its help say "the forced command refuses the peer".
  After a revoke, only the server's policy check refuses the peer.
- The per-peer SSH keys and the pinned loopback ports are created and recorded, but no connection uses them.
- `lym peer serve on --own-user` records the mode, and no server runs under it.

## To check by hand

- The farm start log lies at `/var/lib/lymfarm/<peer>/start-<hub>.log`.
  Check that `docs/gate-farm.md` and `FarmStartScriptPrefix` in `internal/lymdirs` leave no reader at the old path.
- `lym gate farm pair --ssh` naming another destination than the chosen peer's keeps the flag's value and starts nothing
  (`runFarmPair`, `otherPeerLine`).
  Check that the chosen peer never silently replaces the flag.
- The way forward for an unreachable peer (`reapprovalSteps` in `internal/gatecli/farmpeer.go`) keeps the accepted hubs
  and slot cap.
  Check that its commands work as printed.
- A request queued before the peer's cap was lowered is queued again (`answerLease`).
  Check that no grant passes the new cap.
- Server-side refusal and cap enforcement rest on tests in `internal/farmserve` and the peer-link test in `internal/gatecli`.
  Check that they cover a revoke, `serve off` and a full cap while a request waits.
- A queue report of 0 slots weighs as a farm with no free slot (`NoSlotWait` in `internal/gateslot/chooser.go`).
  Check that a fully taken farm is never chosen as free.
- The `lym gate farm start` help lacks a space before `gate.farm.slots` ("fewer slots thangate.farm.slots"),
  in `internal/gatecli/farmssh.go`.
- Linking two real machines, with a run sent from one to the other, is worth doing before relying on the feature.

## Merge danger

**Door:** one-way
**Blast radius:** farm

A revert does not restore the pairings that an upgraded farm server deletes at start,
since an earlier build's pairings name no peer or origin.
The farm protocol and the stored pairing layout change too.
