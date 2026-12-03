---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- **F2** (`a762ca978`): `runFarmAttempt` sets `dependenciesSent` once `dependencies.Write` returns nil,
  and fills `SentDependencies` only then.
  `FarmLease.upload` calls the tree writer synchronously inside `Run`, so the flag is read after it is written.
  No test added or changed for it, since the finding is no coverage gap; no test fails with this guard removed.
- **F3** (`0ad36d815`): the missing-package subtest also asserts `Discovered == 0` and `Passed == 0`.
  Both facts the review left unverified were checked: a restore against the absent source records no discovered test (the subtest passes),
  and with the feed made reachable and a failing test added, the subtest failed on this assertion alone
  (`Discovered:3 Passed:2 Failed:1 ...; want no test run`).
- **F4** (`0ad36d815`): the second subtest removes both projects' `obj` directories after its restore.
  The test passes, so nothing on the hub side of the farm-routed tier needs `obj/`.
  Red check: with the lock-file branch of `worktreePackages` inverted,
  `TheFarmGetsWhatItLacksOnceAndMatchesTheLocalRun` failed, the farm's restore finding no package source (`error NU1301`).
- **F5** (`530251c57`): the feed README says every `.nupkg` holds a nuspec and `[Content_Types].xml`,
  and that `Fixture.Greeting` and `Fixture.Numbers` also hold a source file.
- **F6** (`65b5138c5`): the doc of `dotnetPackageReferences` names a .NET fixture's test project.
- **Self-check** (`0bfda5e12`): the missing-package subtest also asserts that the output holds `error NU1301`.
  Red check: with the feed made reachable and a source file that does not compile added,
  `APackageThisMachineLacksFailsTheRunNamingIt` failed with `want it to hold "error NU1301"`.

Test runs, all passing:
`lym gate test --tier 0 --tier 1 ./internal/gatecli -- -run 'Farm|DotnetFixture' -v` ran on the farm, which has no `dotnet` on `PATH`,
so both .NET fixture tests skipped there.
`lym gate test --host local --tier 1 ./internal/gatecli -- -run 'DotnetFixture' -v` then ran both on this machine,
and `-run 'TestFarmRunOfADotnetFixture'` passed again with the self-check assertion.
Every red check ran with `--host local`, and every break was restored; the tree is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW (the F3 assertion rules out a failing test but not another failure that runs no test): fixed.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
