---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:36
    summary: The figures lack the after package_costs figure the board entry's Measure asks for; the one CPU figure given is a before figure from an older record, not from the before run the table uses
    fix: "In `## Figures` of `_lym/landing/summary.md`, replace line 36 with the package's CPU figures from the same two calls the table compares, read with `lym gate report --slug gatecli-test-cost-cut`. That is the tier 2 run on septim at 13:25:50 with 211.5 cpu_seconds before, and the one at 13:32:53 with 145.8 cpu_seconds after, whose `package_costs` latest for `internal/gatecli` is 106.6 s user and 39.2 s system. Put them in the table as a row of their own. Add that `slowest_tests` holds no row for the package, so the slowest tests come from the `-v` runs. Then revise the second bullet of `## To check` (lines 47-50), which puts most of the wall-time drop down to a quieter machine: weigh that guess against the CPU drop from 211.5 s to 145.8 s between the two calls, or drop the guess."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:29
    summary: The after column gives no sign that the after run reached the changed .NET tests, which a dotnet-less machine skips
    fix: "In the `## Figures` table of `_lym/landing/summary.md`, add a row with the after run's times for `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and `TestGateTest_FailureAndObserverFlows`, taken from that run's `-v` output. If the output is gone, use the skip count: both calls `lym gate report --slug gatecli-test-cost-cut` lists for tier 2 report 3 skipped tests, the before call included, and the before call's slowest test is the .NET farm test. Unverified: which tests those 3 skips are, since the report does not name them."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:46
    summary: The description does not say that the verify call left two changed tests unrun, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks and TestGateTest_DotnetFixture
    fix: "Add a bullet to `## To check` in `_lym/landing/summary.md`. It names `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and `TestGateTest_DotnetFixture` as tests the change's own check did not run, since both carry `//lym:only upkeep`, and gives the call that runs them: `lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks|TestGateTest_DotnetFixture)$'`."
  - id: F4
    severity: NIT
    class: consistency
    origin: handler
    location: internal/gatecli/dotnetfixture_integration_test.go:182
    summary: "The `dotnetProbe` doc comment puts a number on how many times the probe starts dotnet (\"three times\"), which goes stale as soon as the probe changes"
    fix: "In `internal/gatecli/dotnetfixture_integration_test.go:182`, reword the line to `// Each probe starts dotnet more than once, a restore among them, so the binary's .NET tests share one.`"
---

All three commits only touch tests.
What each fold and the shared probe proved is still proved, so no finding is raised against the code's behaviour.
The findings are about the change description's figures and one comment.

### [MEDIUM] The figures miss the after package_costs figure and pair an older CPU figure with the new runs

**Location:** `_lym/landing/summary.md:36`
**Issue:** The board entry's Measure asks for figures that start from `lym gate report`'s slowest tests and `package_costs`, before and after.
The description gives one `package_costs` figure, 75.2 s user and 24.1 s system.
It comes from an older record, not from the 13:25:50 before run the table uses (211.5 cpu_seconds), and no after figure sits beside it.
The after cost is 106.6 s user and 39.2 s system, which a reader would compare with the older 99.3 s total and take for a rise.
Against the before call that matches it, the after cost is a fall.
The `## To check` guess that the rest of the wall-time drop comes from a quieter machine also ignores the CPU drop between those two calls.

### [LOW] No sign the after run reached the changed .NET tests

**Location:** `_lym/landing/summary.md:29`
**Issue:** The after column names `TestFarmListenerLifeCycle` as the slowest test and gives no time for the .NET tests the change reshapes.
Each of those tests skips when `dotnet` is not on PATH, so a run on such a machine would show the same kind of drop.
The figure carries no count, log line or test time that shows the changed path ran.

### [LOW] Changed tests the verify call left unrun are not named

**Location:** `_lym/landing/summary.md:46`
**Issue:** The change's verify call did not run `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` or `TestGateTest_DotnetFixture`, and the description does not name either test or the call that runs them.
This review ran that call on the branch, and both passed: 4 discovered, 4 passed, wall 20.1 s, on farm septim.

### [NIT] The probe's doc comment counts how many times it starts dotnet

**Location:** `internal/gatecli/dotnetfixture_integration_test.go:182`
**Issue:** "starts dotnet three times" is a tally the comment repeats from the code below it.
It goes stale without notice once a probe step is added or dropped.

## Focus verdicts

- **The removed umask test against the surviving farm test:** not a defect.
  The surviving test runs at tier 1 where the removed one ran at tier 2, so the umask property now runs in more calls.
  Under `ownCaches`, the farm unpacks the packages it is sent under umask 077 itself, where the removed test could reuse shared caches another server had written.
  Its verdict check (`Outcome`, `Discovered`, `Passed`, `Failed`, `Failures`) holds the removed test's `Passed == 2 && Failed == 0` and more.
  The header and doc comments match `rig.serverUmask = "077"`.
- **`dotnetBuildSteps` folded into `TestGateTest_FailureAndObserverFlows`:** not a defect.
  `f.step` runs `reset` before every step.
  That resets both worktrees to the seed, cleans the tree directories, removes the green record, rewrites the config and rewrites the plan.
  Stand-in records go to a per-call temp dir, `requireFree` frees the slots, and the observer step's in-process `RunGate` does not reach the dotnet steps' child gates.
  A failing earlier step ends only its own subtest.
- **The once-per-binary dotnet probe:** not a defect.
  Every caller passes `exec.LookPath("dotnet")`, the environment is the same `dotnetEnv()`, and a failure fails every caller with the old message.
  The temp dir moved to `lymtemp`, which `PATTERN-lym-files` asks for.
- **The change description against Measure:** F1, F2 and F3.
  The unit weights (12 total, farm 4, scopes hub 2) and the claim that the surviving test runs at the lower level match `heavytree_test.go` and the code.

## Rejected

- The `os.RemoveAll` error in `probeDotnetTestPackages` is ignored, where a failed `t.TempDir` cleanup used to fail the test: it only affects cleanup, and no test asserts on that removal.
- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` carries `//lym:only upkeep`, but `PATTERN-test-speed` says farm-rig tests name `finalize`: the marker was there before this diff, so it is not this change's finding.
- The research reports that still name the removed umask test: they are measurement reports, exempt from going stale.
