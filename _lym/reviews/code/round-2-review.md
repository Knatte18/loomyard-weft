---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/gatecli/farmattempt.go:342
    summary: "The entry's fourth assertion asks that a package missing from the hub's own cache fail the run with a refusal naming the package and a way forward; at HEAD runFarmAttempt still turns that error into a fallback, runGreenAware prints \"runs on this machine, not the farm\" and runs the tier locally, and the run fails only because the fixture's nuget.config names an absent source, which the subtest pins by asserting \"error NU1301\"."
    fix: "Build the refusal for the NuGet case and keep Go's fallback, which farmmodules_integration_linux_test.go's AModuleTheCallerCannotGetRunsTheTierHere pins with a passing local run. (1) In internal/farmlisten/dependencies.go, add an exported sentinel error, for example `var ErrPackagesLacking = errors.New(...)`, with a doc comment, and have packageArchive wrap it in the error it returns at lines 337-338 (`%w`), keeping that message's package names and its `dotnet restore` way forward; leave moduleArchive's error as it is. (2) In internal/gatecli/farmattempt.go at line 341, when errors.Is(err, farmlisten.ErrPackagesLacking), return tierResult{refusal: fmt.Sprintf(\"gate test: %s cannot run on the farm: %v\", tierName(run.number), err)} instead of the fallback; runFarm (farmroute.go:220) already hands a refusal to e.report, which exits through output.Err with halt (run.go:916-917). Keep the fallback for every other Dependencies error. (3) In internal/gatecli/farmdotnet_integration_linux_test.go, APackageThisMachineLacksFailsTheRunNamingIt: drop the \"runs on this machine, not the farm\" and \"error NU1301\" wants and assert that the output holds \"lacks Fixture.Words@1.0.0; way forward: run `dotnet restore` in the worktree\" and does not hold \"runs on this machine, not the farm\"; replace the record checks with a check that rig.records(t) grew by no record, since a refusal ran no command. Update the first bullet of _lym/landing/summary.md's Design decisions and the subtest bullet of What changes to describe the refusal. Unverified: the exit code output.Err returns for a refusal, which the gate helper's want must match (read output.Err before choosing it); whether e.report writes a run record for a refusal; and that the reworked subtest fails when the code still falls back, which the fixer checks by running it."
prior:
  - id: F1
    status: open
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
---

### [BLOCKING] A package the hub's cache lacks still falls back to a local run instead of failing with a refusal

**Location:** `internal/gatecli/farmattempt.go:342`

**Issue:** The board entry asks the test to assert that "a package missing from the hub's own cache fails the run with a refusal that names the package and a way forward."
The parent ruled this in scope last round, and the decision record carries no `Added after Discussion` entry accepting the fallback.
At HEAD, `runFarmAttempt` turns `tree.Dependencies`' error into `tierResult{fallback: ...}`.
`runFarm` returns that as `runEnd{fallback}`, and `runGreenAware` (`internal/gatecli/run.go:796-819`) prints "runs on this machine, not the farm" and runs the tier locally.
The run fails only because the fixture's `nuget.config` names an absent source, so the local `dotnet test` restore fails with NU1301.
In a worktree whose restore can reach a feed, the same call would restore locally and pass, and the missing package would fail nothing.
The subtest `APackageThisMachineLacksFailsTheRunNamingIt` asserts the fallback line and "error NU1301", so it pins the workaround, not the refusal the entry asks for.
The change description's first design decision states the writer's choice to keep the fallback; no ruling backs it.
The Go case at `farmmodules_integration_linux_test.go:177-190` pins a fallback whose local run passes, so the refusal has to be limited to the NuGet path.

## Prior findings

- F2: resolved. `dependenciesSent` is set in `sendTree` after `dependencies.Write` succeeds, and the record's loop runs only when it is set.
  `FarmLease.Run` (`internal/gateslot/farmlease.go:114-142`) calls the tree writer synchronously before it returns, so reading the flag afterwards has no race.
  A no-verdict attempt lost or cancelled before the dependencies went out now lists none; a follow-up lease answers with no missing dependencies, so a budget re-run lists none either.
- F3: resolved. The subtest asserts `Discovered == 0` and `Passed == 0`. F1 replaces these checks.
- F4: resolved. `TheFarmGetsWhatItLacksOnceAndMatchesTheLocalRun` removes both projects' `obj` directories after its restore, so the hub's scan in `internal/farmlisten/dependencies.go` reads the lock files alone, and the first run must list all of `farmDotnetPackages`.
- F5: resolved. `unzip -l` shows `Fixture.Greeting` and `Fixture.Numbers` each hold their nuspec, `contentFiles/cs/any/<Name>.cs` and `[Content_Types].xml`, and `Fixture.Words` holds its nuspec and `[Content_Types].xml` alone, which the README now states.
- F6: resolved. The doc of `dotnetPackageReferences` now names no single fixture, which fits its three users: `dotnetFixtureFiles`, `farmDotnetFixture` and the probe in `requireDotnetTestPackages`.

## Focus verdicts

- Missing-package behaviour: does not meet the entry; see F1.
- Run record: `SentDependencies` is filled only after the dependencies were written. This holds on finished, lost, expired and cancelled attempts, and it matches the field's doc in `internal/gateslot/runlog.go`. No defect.
- Test strength: the farm-run subtest shows that the lock files alone name what is sent. The missing-package subtest ties its failure to the local restore, not the missing package; this is part of F1.
- Descriptions: the README matches the archives, and the constant's doc matches its users. No defect.

`go vet ./internal/gatecli ./internal/gateslot` passes.
