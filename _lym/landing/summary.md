# Cut the farm integration tests of internal/gatecli

The farm integration tests take most of the test time of `internal/gatecli`.
This change cuts their work, and one production decision moves so that it can be tested without a live farm.

Per-test wall time of the farm tests after the change, from the 38.5 s tier2 call on `5b8e1e7da` (see Times).
A subtest line times the run itself.
The rest of a test's time holds its rig setup and its waits, which the figures do not separate.
A test without subtests has no split.

| Test | Test wall | Subtests, the runs | Setup and wait |
|---|---|---|---|
| `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` | 33.6 s | 0.4 s, 14.6 s | 18.6 s |
| `TestFarmListenerLifeCycle` | 31.4 s | none | 31.4 s |
| `TestFarmFlowsOnOneLiveFarm` | 29.9 s | 0.1, 6.7, 1.0, 8.4, 5.1, 0.8, 1.7, 0.8, 0.1 s | 5.3 s |
| `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` | 22.8 s | none | 22.8 s |
| `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` | 18.9 s | none | 18.9 s |
| `TestFarmListenAuthenticatesTheFarm` | 3.2 s | none | 3.2 s |
| `TestFarmPair` | 3.2 s | none | 3.2 s |

- What the end of a farm attempt makes of its tier run is now `farmcore.AttemptEndOf`, a function from plain facts.
  It replaces the switch in `runFarmAttempt`, and the order of the cases and the printed lines are unchanged.
  `TestAttemptEndOf` holds the cases as tier0 rows.
- The live rows for low free space and for a farm refusal are removed, along with the program that shrank the farm's RAM root.
- The .NET package test no longer runs the tier on this machine to compare against.
  Its farm runs are checked against literal expectations: command, run directory, and two tests discovered and passed.
  The package the test takes away from this machine is moved aside and back instead of restored a second time.
- The umask 077 .NET test now runs in parallel.
  Only its farm server starts under the umask, so the test process keeps its own.
- The test-time study, its index entry, `docs/overview.md` and the leaf-packages pattern are updated to match.

## Times

Wall time of `internal/gatecli`, two calls per tier, from
`lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`:

| Tier | Before | After | Target |
|---|---|---|---|
| tier1 | 43.5 s, 41.1 s | 37.2 s, 34.6 s | 20 s |
| tier2 | 56.5 s, 50.7 s | 36.7 s, 38.5 s | 30 s |

Both targets are still missed.
The after figures were measured on `5b8e1e7da`; the commit after it changes docs alone.
The 36.7 s call failed: a .NET farm run crashed the CLR, and the tier ran again on this machine.

## Design decisions

- The live rows that reach a cancel, a lost result and a passed deadline through a real farm stay.
  So does the pytest row that writes no JUnit file, which pins how `runFarmAttempt` derives the results-file facts.
- The umask 077 check keeps its own test and farm.
  It is a tier2 test and the package test is tier1, so folding them would move tier2 work into every tier1 run.

## To check by hand

- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` (`internal/gatecli/farmdotnet_integration_linux_test.go`)
  fails now and then.
  A farm run in `TheFarmGetsWhatItLacksOnceAndPassesBothTests` crashes with `Internal CLR error. (0x80131506)`,
  exit 134, and the tier runs again on this machine.
  The first farm run can crash as well as the second: on `5b8e1e7da` it did in 1 of 3 runs of the test alone.
  The base's test was not run, so whether the crash predates this change is unverified.
  With the earlier flow put back (local run first and a second restore), the test still crashed in 3 of 6 runs.
  The cause is not found; it appears to lie in the farm server or the .NET runtime.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
