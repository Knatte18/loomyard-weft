# A farm starts and updates its own farm server

A farm machine's own peer service now starts its farm server, keeps it running and updates it.
Machines that send runs no longer log in to the farm, start its server or deploy to it.

## What changes

- While a machine has joined with `--farm-for`, its peer service keeps the farm server running.
  It stops the server once the role goes and no run is active.
- On a machine that serves as the operator's own user, the service acts through the server's systemd user unit.
  On a machine with a farm user, it logs in to that user over the machine's own loopback sshd, with a key made for that alone.
  No other machine's key reaches the farm user, and the key works from a loopback address only.
- A farm user's server still takes a new release from its machine's release share by itself.
  The peer service puts the release in through the login when no server runs,
  or when a server with no run has neither taken nor refused it for ten minutes.
- When the server of a release put in that way does not start, the farm stays down and nothing is swapped back.
  The release is recorded as failed and not tried again.
  `lym peer list` names it with its cause and two ways forward: deploy a newer release, or mend the cause and run `lym peer start`.
  `lym peer list` also names a release the running server refused.
- A peer service restarts when the installed `lym` is another build than its own, whatever installed it.
  It first takes no new run and waits until no run it relays is active.
- `lym gate farm pair` and `lym gate farm start`, with `--repin`, are gone, and so are the sender's deploy over SSH and its swap back.
  A hub's gate call makes the farm token and starts the listener when the farm is on and `gate.farm.peers` names a linked peer.
- A farm server takes the release key from its own machine and never from a caller.

## Design decisions

- A server that holds a run is never ended for a release.
  Before the service puts a release in under a serving server, it has that server hold new grants and checks that no run is active.
- A failed start or login is tried again after a wait that doubles from a minute to fifteen, and at once after a change of the peer record.
- The policy lists the covered senders with the hubs each link names, and the server checks every lease against them.
  It carries the machine's own login key as an entry of its own, under which no run is taken.
- `gate.farm.ssh` stays in the config template with no reader left.
- The peer setup script's sshd drop-in now sets `AllowTcpForwarding no`.
  That also stops the operator's own `ssh -R` and `ssh -L` through that sshd, which `docs/gate-farm.md` says.
- The setup record no longer holds the boot id, and the script's revision rises, so every farm with a farm user must run the script again.
- `lym machine start` on an own-user machine now starts the farm server for the farm role alone, also before a covered sender has named a hub.

## Tests

No test was run while this was written; the packages were compiled, vetted and linted.

- `TestAFarmUsersServerFollowsTheReleaseItsOwnMachineHolds`, in the new `internal/farmlive/ownfarmserver_integration_linux_test.go`,
  drives a peer service that installs, starts, stops and updates its own farm user's server, a failed release included.
  No test of the package ran a peer service that keeps a server.
- `TestTheFarmServersNextStepNeverEndsARunAndNeverRepeatsAFailedRelease`, in the new `lymnet/farmserve/serverkeeper_test.go`,
  covers the choice between leaving, stopping, starting and updating the server, which is new.
- `TestRecordFarmMachines` in `internal/gatecli` covers the record of farm machines a gate call writes, in place of the pairing's test.
- A new subtest in `lymnet/peerservice` holds that the peer service restarts on another build only after its runs ended.

## To check by hand

- Move two linked machines by the three steps in `docs/gate-farm.md`, "Moving machines an earlier build linked".
  Then make a gate call on the sender and see its run on the farm.
- Make one tier 1 gate call in each allowed direction, which must pass.
  Make one in a direction the roles do not allow, which must be refused naming the role.
- On a farm with swap on, check after one run that the server's `memory.swap.max` and `memory.swap.current` both read 0.
- On a farm with a farm user, run the peer setup script and check that `lym peer list` no longer names it as lacking and the farm server runs.

## Merge danger

The farm is down from the first machine's upgrade until both machines have joined.
A revert does not bring back the earlier links and keys that a join removes, nor the sshd settings the setup script wrote.

**Door:** one-way
**Blast radius:** farm
