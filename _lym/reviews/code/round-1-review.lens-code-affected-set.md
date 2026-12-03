```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what calls, reads, asserts or documents it, and flag anything the diff leaves wrong.

**Affected set per change**

- **`gateslot.RunRecord.SentDependencies` (`sent_dependencies` key), `internal/gateslot/runlog.go:114-116`.**
  - The only writer is `runFarmAttempt` (`internal/gatecli/farmattempt.go:469-471`). Covered.
  - The only reader that asserts it is the new test (`farmdotnet_integration_linux_test.go:236`). Covered.
  - `TestWriteRunRecord` (`internal/gateslot/runlog_test.go:31-46, 125`) round-trips the record and lists the omitted keys. It does not hold the new key, but it still passes, because the key is `omitempty` and the value stays nil there. Covered, since the test is not made wrong.
  - No test reflects over `RunRecord` with a `//lym:seam` marker: a grep for `lym:seam.*RunRecord` found none. Covered.
  - No doc, spec, stencil or PATTERN file lists the run record's keys. A grep found that `transfer_seconds`/`TransferSec` appear only in `runlog.go`, `runlog_test.go` and `farmattempt.go`, so no doc needs the new key. Covered.
  - PATTERN-tolerant-records: the key is additive and `omitempty`, and older readers ignore it. Covered.
- **`requireDotnetTestPackages`, extracted from `dotnetFixtureFiles`, `internal/gatecli/dotnetfixture_integration_test.go:175-214`.**
  - It has two callers: `dotnetFixtureFiles` (line 110) and the new test (line 287 of the new file). Covered.
  - The skip claims in the docs of `TestGateTest_DotnetFixture`, `writeDotnetFixture` and `dotnetFixtureFiles` (lines 33, 88, 106) stay true. Covered.
  - The doc of `dotnetPackageReferences` (line 22-23) still says "the fixture's test project". The constant now feeds two fixtures and the probe. That is a NIT, below.
- **Committed folder feed `internal/gatecli/testdata/nugetfeed` (three `.nupkg` files and `README.md`).**
  - `cmd/lym/csharpfixtures_integration_test.go:84-107` compiles every `.cs` file under a `testdata/` directory. The feed's `.cs` sources sit inside the zip archives, not on disk, so the guard does not pick them up. Covered.
  - Nothing else in the tree reads `nugetfeed` or a `.nupkg` under `testdata`. Covered.
- **New test file `farmdotnet_integration_linux_test.go`.**
  - It reuses existing rig helpers unchanged: `newFarmRig`, `rig.write`, `rig.gate`, `rig.records`, `rig.startFarm`, `rig.server`, `rig.ramRoot`, `setGateKey`, `callEnv` and `dotnetEnv`. No signature changes. Covered.
  - Repository rules met:
    - PATTERN-test-speed: one `tiergate.Require(t, 1)` tier, `//lym:only upkeep` as a test that builds a real .NET project needs, `t.Parallel`, and skips that each name a prerequisite.
    - PATTERN-test-stand-ins: config is written through `configengine.Set` via `setGateKey`, and records are read through `gateslot.ReadRunRecords`.
    - PATTERN-test-isolation: the farm is started only through `lymbin.StartFarm`, via `startServer`.
    - The `_linux` file name keeps the farm test to Linux.
  - Covered.
- **Commit messages and departures** (`git log 5b79ada3..HEAD`). No commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The probe refactor moves its assertions and skips into `requireDotnetTestPackages` without loosening any of them. Covered.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land. Covered.
- **Stencil wording.** The diff changes no stencil. Not applicable.

**Findings**

1. NIT, class `consistency`, `internal/gatecli/dotnetfixture_integration_test.go:22-23`.
   - The doc of `dotnetPackageReferences` reads "the test packages the fixture's test project references".
   - After the diff, the constant feeds the test projects of both .NET fixtures and the probe project in `requireDotnetTestPackages` (lines 204, 202 of the new file).
   - "The fixture's" no longer names a single fixture.
   - Evidence: `dotnetfixture_integration_test.go:22-27, 204`; `farmdotnet_integration_linux_test.go:202`.

No other member of the affected set is left wrong.

**Tool calls**

1. Grep for `RunRecord` literals, reflective readers, `//lym:seam` markers and `transfer_seconds`/`TransferSec` mentions across the tree. My context held only the earlier grep for the new key, not reflective or enumerating readers of the struct.
2. Grep for the C# `testdata/` fixtures guard in `cmd/lym`, and for any reader of `.nupkg` or `nugetfeed`. My context lacked the guard's directory rule, which decides whether the new feed trips it.

I created no throwaway repositories.
