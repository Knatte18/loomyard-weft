```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced each change the diff makes to everything that calls, reads, asserts or describes it.

**Per change, the set found, and whether the diff covers it**

1. **`runBuild` runs a crashed build once more** (`internal/gatecli/build.go:45-75`).
   - Callers `run.go:674`, `farmroute.go:474` and `farmroute.go:618`, plus the tests `tierrun_test.go:284`, `tierrun_spawn_test.go:329` and `tierrun_memorycap_linux_test.go:222`: the signature is unchanged. Covered.
   - Docs updated by the diff: `docs/dotnet-hub.md:68-69`, `docs/overview.md:1214-1216`, `internal/gatecli/doc.go:96,286-290,462-463`, `pattern/PATTERN-gate-slot.md:25-26`, `internal/gateslot/config.go` (the `BuildStep` doc), `internal/gateslot/tiers.go` (the `SharedBuild` doc) and `internal/gateslot/template.yaml:56`. Covered.
   - `internal/gatecli/doc.go:279` still says "run once per call here", but the build paragraph after it states the rerun. Covered.
   - `internal/gateslot/template.yaml:17`, which describes the `shared_build` key, still says "once per call on this machine". **Not covered: F-A.**
   - `internal/gatecli/cli.go:67` and `cli.go:178` describe `rerunDelay` as a tier's wait only, but the build rerun now uses it too. **Not covered: F-B.**
   - The `buildDone` field doc at `internal/gatecli/run.go:546` says only that it is set once the shell starts. It now goes back to false when the rerun's shell cannot start (`build.go:62`). **Not covered: F-C.**
   - Readers of build records:
     - `gateslot/chooser.go:325` and `gatecli/detachwait.go:107,123,127` skip or exclude records with `Build` set.
     - `report.go:254` counts both build runs and adds both walls to `buildSeconds`; both runs did take that time.
     - `gateslot.FailedTier` and `landingshed/verifygate.go:124-126` read summary lines, and only the run whose exit decides prints one.
     - Covered.
   - Tests that set the build exit through `helperBuildExitEnv`: `scopes_integration_test.go:716` and `test_integration_test.go:1020` use 3, and `test_integration_test.go:1137` uses 1. None of these is a crash code, so they keep one build. Covered.
2. **The build's exit code now comes from `gaterun.TierExitCode` instead of `exitCodeOf`.**
   - `buildExit`, `reportBlocked` and the call's exit code now carry 128 plus the signal for a crash signal.
   - A SIGKILL from the memory cap still reads as 1.
   - `exitCodeOf` keeps its other callers in `run.go` and its test in `exitcode_integration_test.go`.
   - Covered.
3. **`noTestRanReason` adds a reason for a crash signal** (`redfirstdotnet.go:163-171`).
   - The existing row asserts "before any test ran", which still holds.
   - The integration test matches the new phrase "as its toolchain crashed" (`redfirstdotnet_integration_test.go:106`).
   - No doc or spec quotes the reason.
   - Covered.
4. **`crashSignalOf` is extracted from `tierrun.go`.**
   - The caller is `runnerCrash` at `tierrun.go:651`.
   - The ratchet entry is 1064 and `wc -l internal/gatecli/tierrun.go` gives 1064, which matches `cmd/lym/filelength_test.go`.
   - Covered.
5. **`RunRecord.Rerun` doc** (`gateslot/runlog.go:150-154`).
   - The only reader of `Rerun` is `run.go:797`, on tier records, and a build record never reaches `report`.
   - Covered.
6. **PATTERN declarations and trailers.**
   - The directive declares no PATTERN changes.
   - No commit in the range carries a `Pattern-Departure:` trailer.
   - The edit to `PATTERN-gate-slot.md` follows the behaviour change.
   - Covered.

**Findings**

- **F-A**
  - severity: LOW
  - class: consistency
  - location: `internal/gateslot/template.yaml:17`
  - summary: The `shared_build` key's description still says the build runs "once per call on this machine", though a crashed local build now runs once more. The diff updated the `build` key's description on line 56 but left this sibling line stale.
  - evidence: `internal/gateslot/template.yaml:17` against `:56`

- **F-B**
  - severity: LOW
  - class: consistency
  - location: `internal/gatecli/cli.go:67`, `internal/gatecli/cli.go:178`
  - summary: `rerunDelay` is documented as "how long a tier waits before its one rerun after a resource shortage or a crashed test runner". `runBuild` now also waits it before the crashed build's rerun, so both docs leave out one of its uses.
  - evidence: `internal/gatecli/cli.go:67,178` and `internal/gatecli/build.go:52-55`

- **F-C**
  - severity: LOW
  - class: consistency
  - location: `internal/gatecli/run.go:546`
  - summary: The `buildDone` field doc says it "is set once the build step's shell starts". The diff now sets it back to false when the rerun's shell cannot start, after the first run set it, and the field doc does not say so.
  - evidence: `internal/gatecli/run.go:546` and `internal/gatecli/build.go:61-63`

**Tool calls**

1. `wc -l` of `tierrun.go`, a grep for `helperBuildExitEnv` values in the tests, a grep for `rerunDelay` doc comments, and a list of the docs that name the shared build. My context had none of the line count, the other exit-code tests, the `rerunDelay` doc text or the full set of docs.
2. A grep of the build wording in `python-hub.md`, `gate-farm.md`, `languages.md`, `gateslot/doc.go`, `PATTERN-leaf-packages.md` and `gatecli/doc.go`, plus the `buildDone` field doc in `run.go`. These were docs and a field doc the manifest had not read.

I created no throwaway repositories.
