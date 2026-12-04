# gatecli: the farm flows that need only a live farm share one

Every farm integration test in `internal/gatecli` built its own hub, listener and farm server.
So did each row of the fallback table.
Each farm then got the Go toolchain from its listener and built from a cold cache.
Most of these flows need a farm that is up and judge neither how it starts nor how it is lost.

## What changes

A new top-level test, `TestFarmFlowsOnOneLiveFarm`, runs those flows one after another on one hub, listener and farm server:

- the rows of the former `TestRunFarmAttempt`;
- every row of the former `TestRunFarmFallsBackAndRerunsLocally`;
  the four rows that need a listener with no farm run first, after the pairing and before the server connects;
- the former `TestFarmRunMatchesLocalAndSeesTheWorktree`;
- the former `TestFarmRunGetsTheModulesItLacks`.
  It runs last because it leaves the fixture's `go.mod` requiring a module that only its own proxy serves.

Each former test body is now a helper the shared test calls with the rig:
`runAttemptRows`, `farmRig.runFallbackCase` over `fallbackCases()`, `matchLocalAndSeeTheWorktree` and `getTheModulesItLacks`.
`farmRig.startFarm` is split into the pairing and a new `farmRig.connect`.

The tests that judge a farm's start or its loss still start a farm of their own:
`TestFarmListenerLifeCycle`, `TestFarmListenAuthenticatesTheFarm`, `TestFarmRunSurvivesAStalledClientACutServerAndALostListener` and `TestFarmStatusShowsAWaitThatMovesToThisMachineAndTheDownReason`.

No assertion is removed or loosened.

## Design decisions

- **Tiers declared up front.**
  The shared test declares every tier its flows run before the listener starts.
  A listener can read a half-rewritten config file as one with the farm off, and then drain.
  The matching flow used to declare its tiers itself, before its own farm connected.
- **Local runs pinned to this machine.**
  The matching flow's local half now runs with `--host local`.
  The farm is already live at that point, and before the change no farm was connected yet.
- **Flows run in turn.**
  The flows share the prime's worktree, the listener's wait records and the farm's slots, so they cannot run in parallel.
  The fallback rows ran in parallel before, each on its own hub.
- **The toolchain is sent once.**
  The shared flows now get the toolchain and fill the farm's build cache once, not once per test or row.
  Tests with a farm of their own still pay this setup each.

## Measurements

Both figures come from one whole tier2 run of `./internal/gatecli` with `--host local` on the same machine,
the first on the parent commit and the second on this change.

| Figure | Before | After |
|---|---|---|
| Hubs these flows build / farm servers they start | 12 / 8 | 1 / 1 |
| Test time of the merged flows (s) | 145.8 | 61.5 |
| Test time of every test that starts a farm or listener, the .NET ones aside (s) | 211.4 | 175.2 |
| Package run (s) | 645.3 | 664.5 |

The merged flows' 145.8 s before is the sum of the matching flow (9.2 s), the modules flow (29.7 s), the attempt rows (20.7 s) and the nine fallback rows (86.4 s).
The tests that keep their own farm took longer in the second run: life cycle 7.9 → 27.0 s, authentication 17.0 → 30.4 s, start script 17.2 → 30.5 s.
A test's time includes its wait for the package's bound on heavy process trees.
Both runs also had the two .NET farm tests hold their share of that bound for five-minute timeouts.
In both runs those two tests fail the same way on this machine: the farm cannot install `libicu-dev`.
They also set the package's total, so the package run time shows nothing of this change.
The issue's figures of 55–85 s per farm test came from a run of the whole tier across packages;
run alone, the package's farm tests took 8–30 s each.

## Merge danger

**Door:** two-way
**Blast radius:** tests
