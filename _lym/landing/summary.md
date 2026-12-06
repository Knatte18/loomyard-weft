# gate farm start: install the hub's build first, prune old farm builds

`lym gate farm start` and `lym gate farm pair` now send the hub's farm server build to the farm machine before they start it.
Before this, a farm whose installed `lymfarm` failed its start probe never took a fixed build.
The script ran the installed server whenever its probe passed, and otherwise stopped when the probe failed on the machine, before any fetch; any other failed probe went on to the fetch.
A server whose probe fails never dials the hub, so the update path that normally delivers a new build never ran.
The fix had to be copied onto the farm machine by hand.

The hub also kept every farm build it ever made in `.lym/farm/lymfarm-bin/`, never pruned.
It now keeps only the builds still in use.

## What changes

- **Start script** (`startScriptRun` in `internal/gatecli/pair.go`).
  While no farm server holds the install directory's lock, an installed `lymfarm` of another build than the hub's makes the script fetch the hub's build first.
  The fetch is from the hub's listener by SHA-256, with the same digest check as before.
  When the fetched build passes its probe, it replaces the installed server under the lock, and the installed one is kept as `lymfarm.previous`.
  The script then runs it.
- **Refused builds.**
  A build the farm's update record names as refused is never fetched first, so a build the farm rejected is not pushed back at it.
- **Fallbacks.**
  When the fetched build fails its probe, or cannot be put in place, the script runs the installed or previous server once its probe passes, as before.
  It prints a line saying the hub's build failed its probe when the fetched build fails its probe.
  The earlier fetch after the installed servers fail still runs when the first fetch was not tried.
- **Machine-failure stop.**
  A fetched build whose probe fails on the machine stops the script when no installed or previous server exists.
  `probe` now returns the failure kind, and the new `probe_or_stop` stops on a machine failure as `probe` did.
- **Pruning** (`pruneFarmServers` in `internal/gatecli/pair.go`, called from `startFarmOverSSH`).
  Each start keeps the hub's current build and the builds a connected farm runs, taken from the live listener record, and removes every other file in `.lym/farm/lymfarm-bin/`.
  A copy that a keep is still writing, named by the new `farmServerKeepPrefix`, stays.
  A removal failure is logged as a warning and does not fail the start.
- **Docs.**
  `docs/gate-farm.md`, the `farmdoc.go` package comment, and the `start` and `pair` help texts describe the new order.
  `lymdirs` comments for `FarmServerLockName` and `FarmPreviousServerName` name the start script's use of them.

## Design decisions

- The install happens only under the lock a running server holds, because a running server starts its runners from the installed path.
  A start beside a running server leaves the installed server in place and hands that server the pairing, as before.
- The fetch-first step is skipped when the installed build already is the hub's, so a farm on the current build behaves as before.
- Pruning runs after the hub's build is kept and before the SSH step, so the build the start is about to send is never a candidate for removal.
- A build a connected farm runs is kept, so the hub still holds the file of every build in use.

## To check by hand

- Run `lym gate farm start` against a real farm machine whose installed `lymfarm` fails its probe as the farm user, with a hub build that passes.
  Expect the farm to connect with the hub's build and `lymfarm.previous` to hold the old one.
  The integration tests use a stand-in server; no real farm machine was run.
- Run a start with several connected farms on different builds, and confirm `.lym/farm/lymfarm-bin/` keeps exactly the hub's build and theirs.
  `TestPruneFarmServersKeepsOnlyTheBuildsInUse` covers the removal function, not the choice of builds `startFarmOverSSH` passes it.
- The guard that leaves the installed server alone while a server runs has a test only through the start script's integration test.
  Check that a start beside a running server leaves `lymfarm` and `lymfarm.previous` as they were.

## Merge danger

**Door:** one-way
**Blast radius:** farm
