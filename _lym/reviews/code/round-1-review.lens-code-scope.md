```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each hunk of the diff to the board entry's goal points.

**Decisions.** The record's `## Goal` holds the board entry. The record has no `Added after Discussion` entries.

- **G1:** the fixture is a small C# solution, a library and a test project. It references at least two NuGet packages, one with a transitive dependency, and carries `packages.lock.json`.
- **G2:** a test in the farm's test tier runs a gate tier of the fixture through a farm server started by `internal/testkit/farmkit`.
- **G3:** the hub sends exactly the packages the farm's cache lacks, and a second run sends none.
- **G4:** the farm restores offline from its cache, never from a feed.
- **G5:** the tier's test results match a local run of the same tier.
- **G6:** a package missing from the hub's own cache fails the run with a refusal that names the package and a way forward.
- **G7:** the fixture's packages come from a local folder feed committed beside it, so the test needs no network.

**Changes, each traced to a decision:**

- **C1: `RunRecord.SentDependencies`** (`internal/gateslot/runlog.go:114-116`, `internal/gatecli/farmattempt.go:469-471`). Forced by G3: the test needs an observable record of what the hub sent, and the entry names no other way to see it.
- **C2: `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` with its fixture builder `farmDotnetFixture`, `farmDotnetPackages`, `cachedPackages` and `lowerSorted`** (`internal/gatecli/farmdotnet_integration_linux_test.go`). Traces to G1, G2, G3, G4, G5 and G6.
- **C3: the folder feed, its three `.nupkg` files and its README** (`internal/gatecli/testdata/nugetfeed/`). Traces to G7 and to G1's transitive dependency: `Fixture.Greeting` depends on `Fixture.Words`.
- **C4: `requireDotnetTestPackages` moved out of `dotnetFixtureFiles`** (`internal/gatecli/dotnetfixture_integration_test.go:173-214`). Forced by C2, which calls the shared probe.

**Decisions, each with the changes that build it:**

- **G1:** C2 and C3. The library references two packages, one with a transitive dependency. The lock files come from the test's restore and are not committed, and the fixture has no `.sln`. See finding 2.
- **G2:** C2. `newFarmRig` and `startFarm` start the server through `farmkit.Pairing`, `farmkit.ProbeFlags` and `lymbin.StartFarm`. The test is tier 1.
- **G3:** C1 and C2. The `wantSent` loop covers both runs.
- **G4:** C2. The `nuget.config` source is absent, and the test compares the farm cache's contents with the sent list.
- **G5:** C2. The test compares the farm record with the local record.
- **G6:** C2 asserts on it, but no change builds the refusal the entry asks for. See finding 1.
- **G7:** C3.

**Findings**

1. **BLOCKING · scope**
   - **Location:** `internal/gatecli/farmdotnet_integration_linux_test.go`, subtest `APackageThisMachineLacksFailsTheRunNamingIt` (the `t.Run` block after `rig.startFarm`).
   - **Summary:** G6 asks that a package missing from the hub's cache fail the run with a refusal. The diff keeps the existing fallback instead: the tier runs on this machine, and that run fails only because the fixture's `nuget.config` names an absent source. With a reachable feed the same call would pass, so the missing package does not fail the run.
   - **Explanation on record:** the departure is explained only as the writer's own design decision. No `Pattern-Departure:` trailer and no `Added after Discussion` entry cover it.
   - **Evidence:**
     - `internal/gatecli/farmattempt.go:340-342`: an error from `tree.Dependencies` becomes `tierResult{fallback: ...}`.
     - `internal/gatecli/run.go:796-819`: a fallback prints "runs on this machine, not the farm" and runs the tier locally.
     - The test file's `farmDotnetFixture` sets the absent source in `nuget.config`, and the subtest's `gate(t, 1, farmHost...)` expects exit 1.
     - `_lym/landing/summary.md:41-44` says "It does not change the gate to refuse the call outright."
     - `_lym/discussion/decision-record.md:20` holds the G6 wording.
   - **Fix:** two ways out.
     - Make the gate refuse a farm-routed tier whose dependencies the hub's cache lacks: exit non-zero, naming the package and `dotnet restore`.
     - Or take the departure to the parent for a ruling, since the record has no entry licensing it.

2. **LOW · scope**
   - **Location:** `internal/gatecli/farmdotnet_integration_linux_test.go`, `farmDotnetFixture` and the `restore` closure.
   - **Summary:** G1's fixture "carries `packages.lock.json`", but the lock files come from a restore at test time and are never committed, and there is no solution file. The hub's dependency scan reads both the lock files and `obj/project.assets.json`, which that same restore also writes. Both name the same packages, so nothing in the test shows that the lock file is the input the farm path uses.
   - **Explanation on record:** `_lym/landing/summary.md:48-49` explains the uncommitted lock files (their framework key follows the installed SDK). Nothing explains the missing solution file.
   - **Evidence:** `internal/farmlisten/dependencies.go:162-183` reads both kinds of file; `_lym/discussion/decision-record.md:12-13` holds the G1 wording.
   - **Fix:** remove `obj/` (or its `project.assets.json`) after the restore and before the farm runs, so the lock files alone name the packages. Optionally add a small `.sln`, or state why the fixture has none.

I made no tool calls and created no throwaway repositories.
