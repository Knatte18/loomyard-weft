# A farm starts and updates its own farm server; senders stop deploying

A sender that cannot log in to a farm could never start it,
and foreign logins to the farm user were the largest reach a peer had.
The farm machine's peer service now does that work itself, and no other machine logs in to the farm user.

## What changes

**Starting and stopping.**
While the machine has joined with `--farm-for`, its peer service keeps the farm server running,
and stops it once the role goes and no run is active.
An own-user machine does this through the server's user unit.
A farm-user machine logs in to its own farm user over loopback sshd, with a key made for that alone.

**Releases.**
On a farm-user machine, when no farm server runs, or one with no run has neither taken nor refused the shared release for ten minutes,
the peer service puts it in through the login's `release-install` and starts the server.
A server with an active run is never stopped for this.
If the new server does not start, the farm stays down, nothing is swapped back, and the release is recorded as failed.
`lym peer list` names it with its cause.
A newer release is tried as usual, `lym peer start` lifts the record,
and so does a server that serves that release or a newer one after all.
A farm server takes its release key from its own machine, never from a caller.

**Restart on another build.**
A peer service restarts once the installed `lym` differs from the one it runs, however it was installed.
It first takes no new run and waits for active ones; a gate call of a local hub is refused meanwhile.

**Removed.**

- `lym gate farm pair`, `lym gate farm start` and `--repin`, with the sender's deploy over SSH and its swap back.
  A hub's next gate call with the farm on makes its farm token and starts its listener.
- `gate.farm.ssh` decides nothing.
  A hub that named its farm by it alone must set `gate.farm.peers`.
- A peer is live for farm runs only when `gate.farm.peers` names it.
- Missing farm packages are reported by `lym peer start` and `lym peer list` on the farm machine, not by gate calls.

**Setup script.**
Its revision is raised, so it must be run again on each farm-user machine.
The sshd drop-in now sets `AllowTcpForwarding no` instead of `remote`,
which also stops the operator's own `ssh -R` through that sshd.
The setup record drops the unused boot id.

`docs/gate-farm.md` gives the three steps that move machines linked by an earlier build.
The farm is down from the first machine's upgrade until both ends have joined.

## To check or run

These tests are added or edited here and were not run:

- In `cmd/lym`: `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor`, `TestNetworkModule_EachConcernHasItsOwner`
  and `TestRemovedVerbs_NamedNowhere`.
  Run `lym gate test --tier 0 ./cmd/lym -- -run '^(TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor|TestNetworkModule_EachConcernHasItsOwner|TestRemovedVerbs_NamedNowhere)$'`.
- In `internal/gatecli`: `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle`,
  `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns`, `TestFarmWorktreeFlowsOnOneLiveFarm` and `TestPeerLinkFlows`.
  Run `lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns|TestFarmWorktreeFlowsOnOneLiveFarm|TestPeerLinkFlows)$'`.

On real machines, none of this was done:

- Install the new `lym` on a sender and a farm machine, join both, and run a gate call from the sender on the farm.
- Run one integration-test gate call in each direction the roles allow, and one they do not, which must be refused naming the role.
- On a farm machine with swap on, check after one run that the server's `memory.swap.max` and `memory.swap.current` read 0,
  with the commands in `docs/gate-farm.md`.

Check by hand, each handled in this diff:

- A farm's down reason (`lymnet/farmlisten/state.go`) promises only what `lym peer list` shows.
- A failed-release record does not outlive a farm that serves that release or a newer one
  (`lymnet/farmserve/serverkeeper.go`).
- `pattern/PATTERN-sole-parsers.md` no longer names the deleted lacking-package notice.

## Merge danger

**Door:** one-way
**Blast radius:** farm
