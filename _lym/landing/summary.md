# Cut internal/gatecli test time by sharing its costly setup

The tests of `internal/gatecli` took longer than the 60 s package budget, partly because they repeated setup that can be shared.
Only test files change, and each removed or folded test's checks still run.

- **One .NET probe per test binary.**
  `requireDotnetTestPackages` started `dotnet` for the SDK version, the global-packages folder and a package restore in every .NET test.
  The tests now share one probe, and a failed probe fails each test that asks for it.
- **The umask 077 farm test is gone.**
  `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` now starts its farm server under umask 077,
  so its passing runs show what `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` built a second farm to show.
  The packages sent to that farm are now unpacked under the umask too.
- **The .NET shared-build steps reuse a hub.**
  `TestGateTest_DotnetBuildStep` is now `dotnetBuildSteps`, run last in `TestGateTest_FailureAndObserverFlows` over that test's hub.
  Each step still starts from the seed state.

## Figures

Two runs of the package's tests on the same host, one before the change and one after it.
Each skipped 3 tests.

| | Before | After |
|---|---|---|
| Wall time | 104.5 s | 40.5 s |
| CPU time | 211.5 s | 145.8 s |

The after run's package cost is 106.6 s user and 39.2 s system CPU time.
There is no matching user and system split for the before run.

## To check

- Missing after-change package cost, in `## Figures` above.
  The CPU time row and the user and system split under the table now give it; confirm that they answer this.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
