# Cut gatecli's farm tests; decide a farm attempt's end in farmcore

`internal/gatecli`'s tests are bounded by a shared heavy-tree budget of 6 units, and each farm test holds 2.
A farm test's wall time therefore includes its wait for units,
and the package's wall time follows the total farm work more than any one test.
The .NET farm tests and the shared farm flows were most of that work,
and the umask 077 farm test ran alone, ahead of every parallel test, because it changed the umask of the whole test process.

## What changes

- `farmcore.AttemptEndOf` decides what the end of a farm attempt makes of its tier run.
  It covers a result that judges the code, low free space, a refusal, a JUnit file that did not come back whole,
  a passed deadline, a cancelled call, an error that falls back to this machine, and an end with no result.
  `runFarmAttempt` hands it the facts and renders the line for each end as before.
  `TestAttemptEndOf` holds the cases, the order between them included, as tier0 rows.
- The live rows that only provoked one of those ends on a real farm are dropped:
  the low-free-space fallback row, which built a program and held its run for 3 s while it shrank the farm's RAM root,
  and the attempt rows of a pytest tier that writes no JUnit file and of a farm refusal.
  The live rows that reach a cancel, a lost result and a passed deadline through a real farm stay.
- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` no longer runs the tier on this machine to compare with.
  Its farm runs are checked against the fixture's known result, both tests passed and none failed.
  The package this machine lacks is moved aside and back, in place of a second `dotnet restore`.
- `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` starts only its farm server under umask 077,
  through a shell that sets the umask and execs the server, so it keeps the pid the test reads.
  The test process keeps its own umask, so the test runs in parallel.
  `farmRig.serverUmask` holds the umask a rig's servers start under.

## Times

`lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`, two calls per tier, wall time:

| Tier | Before (e7e532502) | After (fe0fd7b34) |
|---|---|---|
| tier1 | 43.5 s, 41.1 s | 37.3 s, 34.7 s |
| tier2 | 56.5 s, 50.7 s | 57.3 s, 35.0 s |

The 57.3 s tier2 call failed:
the second farm run of `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` crashed the CLR
(`Internal CLR error. (0x80131506)`, exit 134), and the gate ran the tier again on this machine.
Its time holds that rerun.
The figures come from fe0fd7b34; the commit after it changes docs alone.
Both tiers stay above their targets of 20 s and 30 s.

## Design decisions

- The umask check started as part of the package test, whose farm ran under umask 077.
  That farm's second run crashed the CLR in one call, so the check went back to its own test with its one farm run.
  The crash then showed again in a tier2 call with no umask on that farm, so the umask is not its cause.
  It is filed as a board note, `farm-dotnet-clr-crash`, with how to reach it.
- `TestFarmListenAuthenticatesTheFarm` and `TestFarmListenerLifeCycle` keep their own hubs.
  The first starts its listener through `lym gate farm listen` with a known token, and the second needs a hub that has never run a listener.
  Folding either into the shared flows would make that chain longer and save only a hub copy and a farm start.
- The Python farm test keeps its run on this machine.
  That run's build fills the uv cache the hub sends the farm's packages from.
- `lym` and `lymfarm` were already built once per test binary, so no change was needed there.

## Docs

- `internal/farmcore`'s package doc, `docs/overview.md` and `pattern/PATTERN-leaf-packages.md` name the attempt-end decision.
- The test-time study's preamble and its index entry give the before and after times.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
