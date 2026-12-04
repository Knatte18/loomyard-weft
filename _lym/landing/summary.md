# gatecli: farm tests that only need a live farm share one

Many farm integration tests in `internal/gatecli` built a hub, listener and farm server of their own.
Each row of the fallback table built its own hub and listener, and its own farm server unless the row ran with no farm.
A new farm gets the Go toolchain from its listener and builds from a cold cache.
Most of these flows need a farm that is up and judge neither how it starts nor how it is lost.
This change makes them share one, to cut their test time.

## What changes

A new top-level test, `TestFarmFlowsOnOneLiveFarm`, runs those flows one after another on one hub, listener and farm server:

- the rows of the former `TestRunFarmAttempt`;
- every row of the former `TestRunFarmFallsBackAndRerunsLocally`;
  the rows that need a listener with no farm run first, after the pairing and before the server connects;
- the former `TestFarmRunMatchesLocalAndSeesTheWorktree`;
- the former `TestFarmRunGetsTheModulesItLacks`.
  It runs last because it leaves the fixture's `go.mod` requiring a module that only its own proxy serves.

Each former test body is now a helper the shared test calls with the rig:
`runAttemptRows`, `farmRig.runFallbackCase` over `fallbackCases()`, `matchLocalAndSeeTheWorktree` and `getTheModulesItLacks`.
The server start in `farmRig.startFarm` moves into a new `farmRig.connect`.

Tests that judge a farm's start or loss, such as `TestFarmListenerLifeCycle`, still start a farm of their own.

No assertion is removed or loosened.

## Design decisions

- **Tiers declared up front.**
  The shared test declares every tier its flows run before the listener starts.
  A listener can read a half-rewritten config file as one with the farm off, and then drain.
- **Local runs pinned to this machine.**
  The matching flow's local half now runs with `--host local`, since the farm is already live at that point.
- **Flows run in turn.**
  The flows share one worktree, listener and farm, so they are not parallel.
  The fallback rows ran in parallel before, each on its own hub.
  A failure that leaves the shared farm broken can also fail the flows after it, so read the first failing subtest.

## Measurements

Both columns come from one run of all of `./internal/gatecli`'s tests, integration ones included,
with `--host local` on the same machine: before on the base commit, after on this change.
A later commit on the branch edits comments only.

| Figure | Before | After |
|---|---|---|
| Hubs the merged flows build / farm servers they start | 12 / 8 | 1 / 1 |
| Test time of the merged flows (s) | 145.8 | 61.5 |
| Test time of every test that starts a farm or listener, the .NET ones aside (s) | 211.4 | 175.2 |
| Package run (s) | 645.3 | 664.5 |

The test times are sums of per-test times, not elapsed time saved.
Before, the merged flows' 145.8 s adds the matching flow (9.2 s), the modules flow (29.7 s), the attempt rows (20.7 s)
and the fallback rows (86.4 s).
The fallback rows ran in parallel, so their times overlap, and each includes its own wait for the package's bound on heavy process trees.
After, the merged flows are one serial test that waits for that bound once.
The 211.4 s in the next row includes the same fallback sum.

The package run did not get shorter in this measurement.
Some tests that keep their own farm took longer in the second run:
life cycle 7.9 → 27.0 s, authentication 17.0 → 30.4 s, start script 17.2 → 30.5 s.
A test's time includes its wait for the package's bound on heavy process trees.
In both runs two .NET farm tests failed the same way after five-minute timeouts,
because the farm on that machine could not install `libicu-dev`.

## To check by hand

- **The toolchain send and cold build are not once per package** (`internal/gatecli/farmrun_integration_linux_test.go`, `newFarmRig`).
  The aim included running the farm's dependency fetch once per package.
  Only the flows in `TestFarmFlowsOnOneLiveFarm` share one farm's toolchain and build cache;
  other tests that start a farm of their own, such as the life cycle and stalled-client tests, pay for their own again.
  Doing it once for the package would need a toolchain and build store that several farm servers can share,
  and it is unverified that `farmserve` supports that.
- **The package figures do not show the cut** (the measurements above).
  The package run went from 645.3 s to 664.5 s, and some tests with their own farm took longer after.
  The likely causes, waits for the heavy-tree bound and the two failing .NET tests setting the total,
  have no figure that separates them from an effect of this change:
  the shared test holds its `farmTreeUnits` of that bound for one long run.
  The hub and server counts show that less setup is done;
  the drop in the merged flows' summed test time includes overlapping waits and does not say how much elapsed time that saves.

## Merge danger

**Door:** two-way
**Blast radius:** tests
