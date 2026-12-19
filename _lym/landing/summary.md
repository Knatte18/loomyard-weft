# Cut internal/gatecli test time by folding repeated rigs and probes

The tests of `internal/gatecli` ran over the 60 s package budget.
Most of that time was spent waiting, not working:
the package's heavy-tree bound (`heavytree_test.go`) admits 12 units at once, a farm rig takes 4 and a scopes hub 2,
and the slowest tests spent 30–45 s waiting for units before their own work started.
So the package's wall time follows the total time its tests hold units.
This test-only change cuts that total by folding tests that repeated a costly setup into tests that already had it.
Every test keeps what it proves, and no test function is added.

## What changes

- `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` is removed with its file, `farmdotnetumask_integration_linux_test.go`.
  It built a farm rig of its own, restored the C# fixture, paired, started and provisioned a farm and ran the fixture once,
  only to show that a run passes on a farm server started under umask 077.
  `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` now starts its farm under umask 077,
  so its two passing runs show the same, with the NuGet packages the farm is sent also unpacked under the umask.
- `TestGateTest_DotnetBuildStep` becomes `dotnetBuildSteps`, the last three steps of `TestGateTest_FailureAndObserverFlows`.
  Its steps took about 2 s of work, but it forged a scopes hub and held two units of its own for them.
  Each step still starts from the hub's seed state.
- `requireDotnetTestPackages` probes the .NET SDK and its global-packages folder once per test binary.
  Before, each .NET test started `dotnet` three times for the probe, a restore among them.
  A failed probe still fails every test that asks for it.

## Figures

Single-package runs of `internal/gatecli` with the `LYM_TEST_TIER=0-2` flags, `-v`, on the same farm machine (septim):

| | Before | After |
|---|---|---|
| Package time (`go test` `ok` line) | 83.9 s | 28.9 s |
| Run wall time | 104.5 s | 40.5 s |
| Slowest test | 82.5 s, `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` | 26.5 s, `TestFarmListenerLifeCycle` |
| Longest wait for heavy-tree units | 44.5 s | 20.1 s |

Before this change, the package's newest CPU cost at that test level was 75.2 s user and 24.1 s system on septim.

## Design decisions

- The umask property moved into the dotnet package test rather than the other way round:
  that test needs its own caches, and its farm under umask 077 covers both properties with one rig.
  It runs at the lower of the two tests' levels, so the umask property now runs wherever the package test does.
- The heavy-tree unit weights are unchanged.
  The cut comes from holding units for less time, not from admitting more trees at once.

## To check

- The two runs were taken minutes apart on a shared machine, and its load from other runs is not recorded.
  The removed rig and hub account for roughly 170 unit-seconds of about 940 held before,
  which explains some 15 s of the drop; the rest likely reflects a quieter machine during the second run.
  A repeat of both runs under the same load would separate the two.

## Merge danger

**Door:** two-way
**Blast radius:** tests
