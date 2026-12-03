---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/farmattempt.go:342
    summary: The entry asks that a package missing from the hub's cache fail the run with a refusal; the diff keeps the fallback to a local run, which fails only because the fixture's nuget.config names an absent source.
    fix: "Two choices, one for the run's parent. (a) Build what the entry asks: when tree.Dependencies fails for a farm-routed tier because this machine's cache lacks a dependency, end the tier with a refusal (non-zero exit) that names the package and the way forward, instead of tierResult{fallback: ...}, and have APackageThisMachineLacksFailsTheRunNamingIt assert that refusal rather than a failed local run. (b) Accept the existing fallback behaviour, which needs the parent's ruling on record, since the summary's design decision is the writer's own and no Added after Discussion entry licenses it. Leave the code as it is until the parent rules."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmattempt.go:469
    summary: SentDependencies is filled from the lease answer even when no dependency was sent, such as a no-verdict attempt whose run was lost or cancelled before or during the upload, against its doc's claim of what was sent.
    fix: "In runFarmAttempt, declare a bool beside `transfer` (for example dependenciesSent), set it to true inside sendTree right after dependencies.Write(w) returns nil, and wrap the loop at lines 469-471 in `if dependenciesSent { ... }`. sendTree already sets `transfer` the same way, so the closure's write is visible after lease.Run returns."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmdotnet_integration_linux_test.go#TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks
    summary: The APackageThisMachineLacksFailsTheRunNamingIt subtest asserts exit 1 but nothing ties that failure to the missing package; a build or test failure would pass it too.
    fix: "In that subtest, after `out, record := gate(t, 1, farmHost...)`, also assert record.Discovered == 0 and record.Passed == 0, since a restore that cannot find Fixture.Words runs no test. Unverified: that the vstest counter records Discovered 0 for a dotnet test call that fails at restore, and that the assertion fails when the package is present; check both by running the subtest. If F1 takes choice (a), this assertion is replaced by the refusal's."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmdotnet_integration_linux_test.go#TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks
    summary: The fixture carries packages.lock.json only beside obj/project.assets.json from the same restore, and the hub's scan reads both, so the test never shows that the lock file alone names the packages the farm is sent.
    fix: "In TheFarmGetsWhatItLacksOnceAndMatchesTheLocalRun, after restore(t), remove the obj directories of both projects with os.RemoveAll on filepath.Join(rig.prime, farmDotnetDir, \"Library\", \"obj\") and filepath.Join(rig.prime, farmDotnetDir, \"Library.Tests\", \"obj\"), so the hub's scan in internal/farmlisten/dependencies.go reads the lock files alone. Unverified: that nothing on the hub side of a farm-routed tier under the dotnet scoper needs obj/; confirm by running the test."
  - id: F5
    severity: NIT
    class: consistency
    origin: handler
    location: internal/gatecli/testdata/nugetfeed/README.md:10
    summary: The README says each .nupkg holds its contentFiles/cs/any/ source file, but Fixture.Words.1.0.0.nupkg holds only its nuspec and [Content_Types].xml, as unzip -l shows.
    fix: "Rewrite README.md line 10 so it reads that each .nupkg is a zip of its nuspec and a [Content_Types].xml, and that Greeting and Numbers also hold their contentFiles/cs/any/ source file."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/dotnetfixture_integration_test.go:22
    summary: The doc of dotnetPackageReferences still says it lists the test packages of the fixture's test project, but after the diff both .NET fixtures and the probe of requireDotnetTestPackages use it.
    fix: "Change the doc's first line to say the constant names the test packages a .NET fixture's test project references, so it names no single fixture."
---

### [BLOCKING] The missing-package case falls back to a local run instead of being refused

**Location:** `internal/gatecli/farmattempt.go:342`, asserted in the `APackageThisMachineLacksFailsTheRunNamingIt` subtest of `internal/gatecli/farmdotnet_integration_linux_test.go`.

**Issue:** The board entry's fourth assertion asks that a package missing from the hub's own cache fail the run, with a refusal that names the package and a way forward.
The diff keeps today's behaviour instead:
`tree.Dependencies` fails, `runFarmAttempt` returns a `fallback`, and `runGreenAware` (`internal/gatecli/run.go:796-819`) prints "runs on this machine, not the farm" and runs the tier locally.
That local run fails only because the fixture's `nuget.config` names an absent source.
In a worktree with a reachable feed the same call passes, so the missing package does not fail the run.
`_lym/landing/summary.md` calls this the writer's own design decision ("It does not change the gate to refuse the call outright").
The record has no `Added after Discussion` entry and the range has no `Pattern-Departure:` trailer that licenses it.
The choice belongs to the parent.

### [LOW] SentDependencies names dependencies an attempt never sent

**Location:** `internal/gatecli/farmattempt.go:469`

**Issue:** The loop copies `answer.MissingDependencies` into the record on every path that reaches it, no-verdict paths included.
The dependencies travel only inside `sendTree` (`farmattempt.go:393-401`).
When `lease.Run` ends with `finished == false` and no error, as on a lost run, an expired allowance or a cancelled call, the stream may never have been written.
`runFarm` still writes that attempt's record (`farmroute.go:240`).
The field's doc in `internal/gateslot/runlog.go:114` says it holds the dependencies the attempt sent.
The budget rerun under `followUpLease` and the local rerun after the farm are correct: the first names none, and the second writes a fresh record.

### [LOW] The missing-package subtest does not tie its exit code to the missing package

**Location:** `internal/gatecli/farmdotnet_integration_linux_test.go#TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`

**Issue:** The subtest checks the fallback lines, `record.Host == ""` and exit 1.
Any local failure, such as a compile error or a failing NUnit test, gives the same exit code, so the subtest's name claims more than its assertions hold.

### [LOW] The lock file is never the sole input of the hub's dependency scan

**Location:** `internal/gatecli/farmdotnet_integration_linux_test.go#TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`

**Issue:** The entry's fixture "carries `packages.lock.json`", and the test's restore writes the lock files at run time, as the summary explains.
The same restore also writes `obj/project.assets.json`, and `internal/farmlisten/dependencies.go:162-191` adds packages from both files.
Both files name the same packages, so a break in the lock-file branch would not fail the test.

### [NIT] The feed README's archive description does not fit Fixture.Words

**Location:** `internal/gatecli/testdata/nugetfeed/README.md:10`

**Issue:** `unzip -l` of `Fixture.Words.1.0.0.nupkg` lists `Fixture.Words.nuspec` and `[Content_Types].xml` only.
Line 10 says every `.nupkg` holds its `contentFiles/cs/any/` source file.
Line 7 states the case correctly, so the two lines disagree.

### [NIT] The doc of dotnetPackageReferences names a single fixture

**Location:** `internal/gatecli/dotnetfixture_integration_test.go:22`

**Issue:** The constant now feeds the farm fixture's test project and the shared probe as well, so "the fixture's test project" reads as the older fixture alone.

## Focus verdicts

- The fixture is built from strings, and its lock files are written at test time.
  The summary explains both: the `cmd/lym` C# fixtures guard compiles the `.cs` files under `testdata/`, and the lock files' framework key follows the installed SDK.
  The farm path does read the lock files; F4 covers that they are not the sole input.
- Missing-package case: F1 and F3.
- Offline restore: the farm run's `NUGET_PACKAGES` is the farm's own cache (`internal/farmserve/dotnet.go:74`).
  The hub's `NUGET_PACKAGES=hubCache` is session env, which `farmEnv` leaves out.
  The fixture's `nuget.config` clears every source and names an absent path.
  So a run that needed a feed would fail.
  Had the farm fetched more than it was sent, the `/proc/<pid>/root` read of the cache would show the extra packages.
  The assertions would catch a feed restore.
- `SentDependencies` after assignment: F2.
  `checkBudget` keeps the first record, and `followUpLease` names no dependency, so nothing is lost or counted twice.
- `sent_dependencies` readers: no doc, spec or PATTERN file lists the run-record keys.
  The key is additive and `omitempty`, so older readers ignore it.
  The `two-way` door and the `gate` blast radius fit the diff.
- Repeatability: the test packages are pinned at fixed versions, so their closure does not follow the SDK.
  The skips each name a missing prerequisite.
  The subtests run in order on one farm, and the second restores again before it relies on `hubCache`.
  The record comparison covers the command, run directory, discovered, passed and failed counts, and failures.
- Summary and README claims: the package list has sixteen entries.
  `Fixture.Greeting`'s nuspec depends on `Fixture.Words` 1.0.0, and the sources match `Library/Greeter.cs`.
  The README's one wrong claim is F5.

## Rejected

- Code-scope's point that the fixture has no `.sln` file: the entry's "small C# solution, a library and a test project" is met by the two projects that one restore and one `dotnet test` drive. Nothing in the entry's assertions reads a solution file.
