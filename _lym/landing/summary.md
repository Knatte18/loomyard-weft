# Make gate.farm.enabled a hub's one farm switch

`gate.farm.enabled` alone now decides whether a hub's code may leave the machine.
When it is true, tier runs may go to every linked peer that runs tier runs for this machine, with no per-hub list to keep.
A machine that did not join with `lym peer join --send` still sends no code.

## What changes

- **Retired keys.** `gate.farm.peers`, `gate.farm.ssh`, `gate.farm.transport` and `gate.farm.listen` leave the template, and no loader reads them.
  A load warns of each one a default, worktree or machine file still holds, and names the `--unset` that removes it.
- **One-time notice.** A hub with `gate.farm.enabled` true gets a config reinterpretation that keeps the value
  and tells the prime orch once that its code may now go to every farm that serves this machine.
  A value that is no bool, such as an environment marker, is flagged too.
- **Placement.** Every live peer is weighed, and peers of near-equal expected finish go by machine name.
- **Machine names.** `lym gate farm throttle` and the hub view name a farm by its machine name, no longer by SSH host and port.
- **What a link carries.** A machine now names every hub with the farm on to each of its peers, with the hub's origin and OS packages.
  A machine without `--send` does so too.
- **`lym peer list`** no longer reports a hub's listed but unlinked peers.
- **Help text and examples** use neutral machine names.
- **Docs.** `docs/gate-farm.md` is one guide for a tailnet machine, an SSH machine and a WSL farm,
  and `docs/overview.md` matches it.

## Design decisions

- The retired keys get no drop entry, since a machine on an older build may still read a hub's file.
  `configengine.Spec` gains `KeptRetiredKeys` for this.
  When a file also holds another unknown key, the warning names an `--unset` for it instead of the reconcile,
  which would remove the kept keys too.
  An operator's own `lym config reconcile --apply` still prunes them from a default or worktree file.
- The farm machine directory under `farm-machines/` is now named by machine name.
  The next test call moves an earlier directory, so a throttle in force and the paired hubs carry over.
  A directory whose throttle slot a run holds stays in place until a later call.
  A run whose wait ends because the directory moved goes on without this machine's slot,
  so two of this machine's runs can be on the throttled farm at once for that one lease.

## To check by hand

- These tests in `internal/gatecli` are added or edited and were not run:
  `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle`, `TestFarmWorktreeFlowsOnOneLiveFarm` and `TestPeerLinkFlows`.
  Run them with `lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmWorktreeFlowsOnOneLiveFarm|TestPeerLinkFlows)$'`.
- `TestJoinedMachinesLinkAndNoOtherDoes` in `lymnet/peerservice/meeting_integration_test.go`
  no longer asserts that a hub which does not name the peer gets no farm connection.
  With the peer list gone, that case no longer exists.
- Check that the example in the help of `lym creel post`, in `internal/creelcli/cli.go`,
  names none of the operator's own machines.

## Merge danger

**Door:** one-way
**Blast radius:** farm
