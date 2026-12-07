# gatecli tests: farm flows on two farms, a fair and weighted tree bound

Reorganizes `internal/gatecli`'s tier1 and tier2 tests to reduce waiting.
Only tests and the research docs change.

The flows of `TestFarmFlowsOnOneLiveFarm` ran one after another on one farm.
Heavy tests also queued on the binary's bound on heavy process trees.
In a tier1 run made after that test was split, farm tests waited 30 to 39 s for units,
while tests asking for one unit kept overtaking them.
In calls without `--gate`, upkeep-only .NET tests also took much of the time (see below).

The targets are 20 s at tier1 and 30 s at tier2.
The timed commits missed them, and the final commit has not been timed.

## Changes

- `TestFarmFlowsOnOneLiveFarm` is split into two parallel tests, each with its own hub, listener and farm:
  - `TestFarmLeaseFlowsOnOneLiveFarm` takes the flows that place, lease and end runs;
  - `TestFarmWorktreeFlowsOnOneLiveFarm` takes the runs compared with local ones and the modules a farm lacks.
- The fallback rows whose farm run can be scripted run in `TestFallbacksOverAScriptedFarm`,
  with no listener or farm server:
  the shared-build reruns, the resource shortage, and the budget re-runs that the farm refuses or gives no verdict.
- Decisions made on the caller's side are checked at tier0, and their live rows are gone:
  why a barred run stays local, a run request over the frame cap, an overriding tier env and a Go toolchain crash.
  The live attempt row for a 134 exit is dropped, since `TestFarmRerunCause` and the live runner-crash fallback row cover it.
- The tree bound serves asks in the order tests make them, pinned by a tier0 test,
  and a test logs any wait of a second or more.
- The bound weighs a tree by whether it builds.
  It has twelve units: a gate tree takes two and a farm tree four, the same shares as before.
  A light tree takes one: stand-in tier commands, scripted fallback rows, and farm servers that take no run.
- Flow tests that start gate calls one after another hold their units for the whole test,
  instead of queuing again at each step.
- The 2026-12-07 test-speed study and its index entry record this follow-up.

## Design decisions

- The bound's size and weights are unmeasured.
  Up to twelve light trees may now run at once, where six trees could before, with no peak memory measured for either.
  A farm server test may compile the farm server under the light weight, since a binary compiles it once.
- Tests stay on a live farm or hub where they assert on what a real farm, process, lock file or git tree does.
  The red-first, detached-run and runner tests were not examined step by step for rows to move.

## Where the time went

Runs on the base `239b08d26` with `-count=1 -v`:

| Call | Load | Package test time | Longest test |
|---|---|---|---|
| `--tier 1` | 7.1 | 59.6 s | `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` 58.9 s |
| `--tier 2` | 12.4 | 53.0 s | the same test, 48.4 s |
| `--gate darn-write` (tiers 0 and 1) | 13.6 | 54.0 s | `TestFarmFlowsOnOneLiveFarm` 53.2 s |
| `--gate adopt` (tiers 0 to 2) | 11.1 | 37.7 s | `TestFarmFlowsOnOneLiveFarm` 36.6 s |

Four tests are upkeep-only, so a run with `--gate darn-write` or `--gate adopt` skips them:
`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`, `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`,
`TestGateTest_DotnetFixture` and `TestGateRedFirst_Dotnet`.
The first two took 30 to 68 s in calls without `--gate`.

## Times before the later test moves

`lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`,
back to back, before on `239b08d26` and after on `69860393c`.
Later commits moved more rows off the live farm and added tests, so these are not figures for the final code.

| Tier | Pair | Side | Load | Test time | Wall |
|---|---|---|---|---|---|
| 1 | 1 | before | 6.3 | 40.4 s, failed | 41.7 s |
| 1 | 1 | after | 7.6 | 40.3 s | 44.6 s |
| 1 | 2 | after | 7.1 | 45.1 s | 46.3 s |
| 1 | 2 | before | 7.8 | 47.8 s | 48.9 s |
| 2 | 1 | before | 12.7 | 71.2 s | 72.4 s |
| 2 | 1 | after | 16.8 | 53.4 s | 54.5 s |
| 2 | 2 | after | 15.9 | 57.6 s | 58.8 s |
| 2 | 2 | before | 19.9 | 71.4 s | 72.7 s |

At that commit tier2 was lower by more than either side's spread, and tier1 was within it.
The failed run was a .NET farm run crashing the CLR (`Internal CLR error. (0x80131506)`, exit 134),
a known intermittent crash.

## To check by hand

- Time the final commit: two runs on the base and two after, back to back, at tier1 and tier2, with the command above.
  This was not done.
- Both targets were missed in every paired run.
  A next step is fewer unit-seconds, or a bound sized from the peak memory of a loaded run.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
