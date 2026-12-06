# Farm start installs the hub's lymfarm build; the hub prunes old builds

A farm took a new `lymfarm` build only through the update path of a server that had dialled the hub.
Its start script ran the installed server once its probe passed.
When that probe failed on the machine, the script stopped before any fetch.
So a farm whose installed build failed its start probe never reached the update path and never took a fixed build:
someone had to copy the new binary into `/var/lib/lymfarm` by hand.
The hub's farm directory also kept every farm build it had ever sent, at about 11 MB each, and never removed any.

## What changes

- **Start script** (`startScriptRun` in `internal/gatecli/pair.go`):
  when the installed server is of another build than the pairing's, the script fetches the pairing's build from the hub's listener first, by its SHA-256.
  It skips this while a server holds the install directory's lock `lymfarm.lock`, since a running server starts its runners from the installed path.
  It also skips a build the farm's update record (`update.json`) lists as refused, so a build the farm turned down is not forced back on it.
  A fetched build whose probe passes takes the installed server's place under that lock, the installed one becoming `lymfarm.previous`, and runs.
  A fetched build whose probe fails is deleted, and the script goes on as before: the installed server, then the previous one.
  The later fetch runs only when the script has not fetched yet.
  The start script now has two more values, `record` and `lock`.
- **Pruning** (`pruneFarmServers`, called from `startFarmOverSSH`):
  each start keeps the hub's build and removes every other build in `.lym/farm/lymfarm-bin/`, except the builds the connected farms run.
  It leaves a copy that a keep is still writing (`.keep-*`).
  A file it cannot remove is logged and does not fail the start.
- The help text of `lym gate farm start` and `pair`, the package doc's Farm section and `docs/gate-farm.md` now describe the new order and the pruning.

## Design decisions

- The farm fetches the build through the existing bootstrap request, not a second copy over SSH.
  That path already checks the digest and probes before it installs anything, and it needs only the route the farm already uses to dial the hub.
- A fetched build that fails its probe, even on the machine, falls back to the installed server instead of stopping the script.
  A newer build may add a probe that an older, working build does not run.
  If the installed server then connects, the update path refuses the new build and records the refusal, and the next start skips the fetch.
- The script finds a refused build by searching `update.json` for the 64-digit digest.
  That record holds refused builds alone, and its causes name only 12-digit short ids, so the full digest appears only as a refused build.

## Tests

- `TestStartScript/AnInstalledServerOfAnotherBuildTakesTheHubsBuildUnlessTheFarmRefusedIt` (tier 1) installs an older build whose probe fails on the machine.
  With the hub's build listed as refused, the script stops naming the installed server.
  Without that entry, the farm connects with the hub's build installed and the older build kept as the previous one.
- `TestPruneFarmServersKeepsOnlyTheBuildsInUse` (tier 0) checks which kept files stay.
- `TestStartScript/ABootstrapAnswerOfAnotherDigestIsDeletedAndNeverExecuted` now also allows the server's lock file in the install directory,
  since the script takes that lock before its first fetch.

## Merge danger

**Door:** one-way
**Blast radius:** farm
