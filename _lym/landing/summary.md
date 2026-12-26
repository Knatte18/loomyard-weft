# Let a farm keep a hub's files on disk, by default

A farm kept runs' trees, builds and temporary files in its RAM root, and the caches too,
except on a farm that serves as the operator's own user, whose peers' caches already lay on disk.
The RAM root was meant to keep work code off a private machine's disk, which turns out not to be required.
Several large runs at once could fill it, and what it held was lost when the farm was turned off.
A farm now keeps a hub's files on disk unless the hub asks for RAM.

## What changes

- **Hub setting.** `gate.farm.storage: disk|ram`, `disk` by default, is a guard key and travels with each lease request.
- **Two roots.** The farm has a disk root, `disk` below the server's install directory, beside the RAM root at `/srv/lf`.
  Both are laid out alike with directories per peer and share no file, so nothing of a `ram` hub reaches the farm's disk.
  Toolchains stay shared.
- **Existing own-user caches.** At its start the server deletes the caches an earlier build kept
  in `farm-own-user/stores/<peer>`, and they are built anew.
- **Machine setting.** The new `lym peer disk-root` allows or forbids disk, sets the bound or empties the root.
  The default bound is 204800 MB, or half of the disk's free space where that is less.
  Where disk is forbidden, a `disk` hub runs in RAM and the gate call says so.
- **Clean-up.** What no run has used for a day is removed, as is what a dropped peer left, and what a hub left that changed to `ram`.
  Go modules and NuGet packages now count as used at the latest grant that named them, not when they were extracted.
  On a machine that allows disk, the RAM root's caches are removed an hour after its last run, which frees that memory.
- **Status.** `lym gate status` shows `ram_root` and `disk_root` with size, free space and bound.
- **Dropping the farm role.** `lym peer join --farm-for none` no longer ends an own-user server's runs at once:
  the server stops when its runs have ended and its disk root holds no peer's files.
- **Mixed builds.** A hub or farm of an earlier build uses the RAM root.

`docs/gate-farm.md` describes all of this.
The `PATTERN-gate-farm` rule changes from RAM only to: files on disk or in RAM as the hub sets, a `ram` hub's never on disk.

## Design points

- The slots and the queue are one for both roots, so a queue head waiting on one root also holds back requests for the other.
- The farm cannot tell one machine's hubs apart in its caches.
  When a hub changes to `ram`, the disk caches its machine's other hubs share go too, and are filled anew.
- A server that is down when the farm role is dropped, or ends before its disk root is empty, is not started to clean up,
  so those files stay.
- A farm server unit that is active but never serves is no longer stopped when an own-user machine drops the role.
- `lym peer leave` does not wait for the disk root to empty.
  Run `lym peer join --farm-for none` first and wait until the farm server has stopped.
- The setup scripts need no change: the disk root lies below an install directory the Windows script already makes,
  and the server creates the root itself.

## To check by hand

- These integration tests in `internal/gatecli` are changed here and were not run:
  `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle`,
  `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`,
  `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns`,
  `TestFarmWorktreeFlowsOnOneLiveFarm` and `TestPeerLinkFlows`.
  Run them with
  `lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks|TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns|TestFarmWorktreeFlowsOnOneLiveFarm|TestPeerLinkFlows)$'`.
- Files left on disk after the farm role is dropped, in `lymnet/farmserve/rootkeeping.go`:
  the server now removes them before it stops.
  Check that on an own-user machine `lym peer join --farm-for none` leaves the disk root empty and then stops the server.

## Merge danger

**Door:** one-way
**Blast radius:** farm

A revert does not bring back the deleted own-user caches.
It also leaves the disk root and its files on the farm machine, and an earlier build never cleans them.
