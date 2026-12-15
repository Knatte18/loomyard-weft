# Farm pairing holds per machine, not per hub

The SSH key a hub offers the farm machine is its machine's, the same for every hub on it.
Yet `lym gate farm pair` recorded a key and packages per hub path in the farm machine's record (`Keys[hubPath]`, `Packages[hubPath]`),
so a hub on a machine already paired with a farm counted as unpaired until it ran the pair command itself.
This change makes the pairing the machine's: pair once per machine, and every hub on it uses that pairing.

## What changes

- **The farm machine's record** (`internal/gatecli/farmmachine.go`) keeps the farm machine's SSH destination (`ssh`) and this machine's one public key (`key`).
  Packages stay per hub, and the setup script installs their union.
  A pairing writes the machine's key and drops the per-hub `keys` map.
  Until that happens, a record written by an older build still has its per-hub keys authorized beside the machine's key, so no script rendered from it loses a key.
- **`lym gate farm pair` with no `--ssh`**, in a hub whose `gate.farm.ssh` is empty, takes the destination of the one farm machine whose record keeps one (`pairedFarmDestination`).
  It then pairs as before: token, listener, the machine-layer `gate.farm.ssh` and `gate.farm.listen`, the hub's packages in the record, and a start over SSH.
  It refuses when no record keeps a destination, or when more than one does, and names `--ssh` as the way forward.
- **A hub's first gate call** pairs it in the background.
  A call in the hub's own worktree with `gate.farm.enabled` true and `gate.farm.listen` empty runs `lym gate farm pair` detached, once a farm machine paired with this machine keeps its destination.
  The rule is `farmcore.MayJoinFarm` and `farmcore.JoinDue`.
  A join stamp in the hub's farm directory (`lymdirs.FarmJoinStampName`) limits that to once per `farmcore.JoinRetry`.
  The pairing's output goes to `lymdirs.FarmJoinLogName`, and that call's own tier runs stay on this machine.
  Inside a tent no pairing starts, and the call logs a warning, as for the background farm start.
- Whether a hub counts as paired with a farm machine (status bar, throttle, hub view) is now read from the hub's entry in the record's packages, which every pairing writes.
  The status-bar refresh after a throttle change asks the same hubs.
- `startFarmInBackground` and the new `joinFarmInBackground` share `startDetachedFarmVerb` and `touchStamp`.

## Design decisions

- A hub still holds its own listener, token and machine-layer farm keys: each hub runs its own listener and hands the farm its own pairing.
  So a hub that joins the machine's pairing still runs a pairing of its own.
  What it no longer needs is an operator step: the destination comes from the record, and the first gate call starts the pairing.
- The background pairing reuses the whole pair verb, detached, rather than writing the hub's keys inside the gate call.
  Pairing then has a single implementation, and its locks already handle concurrent pairings.
- Joining waits for a farm machine paired with this machine to record its destination.
  Records written before this change keep none, so on a machine with only such records, the first `lym gate farm pair --ssh` from any hub enables joining.
- A hub with the farm off never joins, and a hub that has not joined does not show in the status bar, throttle or hub view as paired.
  So a hub with the farm off never shows a farm field.

## Tests

- `farmcore`: `TestMayStartListenerOrJoinFarm` adds a join column to the listener-start table, and `TestJoinDue` covers the retry span and a machine with no recorded destination.
- `gatecli` `TestWriteFarmMachineSetup` now covers:
  - one machine key shared by both hubs;
  - a new machine key replacing the old one;
  - `pairedFarmDestination` with none, one and two farm machines;
  - the machine key staying authorized when a hub moves to another farm machine;
  - authorization and refusal of the per-hub keys an older record holds.
- `TestFarmPair` checks the refusal for no recorded destination against an empty state directory, since parallel tests write records into the shared one.
  The farm listener flow test dates the join stamp a day ahead so its gate call with no listen address does not pair in the background.

## Merge danger

**Door:** one-way
**Blast radius:** farm

The farm machine record is a file outside the repository, which every lym build on this machine reads.
After a pairing by this build, an older build finds no per-hub `keys`, so it counts every hub unpaired until each pairs again.
A revert also leaves the `gate.farm.ssh` and `gate.farm.listen` that background pairings wrote into other hubs' machine layers.
