```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For every change the diff makes, I checked what calls, reads or asserts it outside the changed lines.

**Per change, the affected set and whether it is covered:**

- **`runServe` pulled out of `serveCommand`** (`internal/boardcli/serveopen.go:88-104`). Covered.
  - Its only caller is `serveCommand`'s `RunE`. The detached spawn still runs `lym board serve` (`serveopen.go:330`), so the binary's serve path is unchanged.
  - The verb's `Long` text promises `{"ok":true,"running":true}` with exit 0. The new tier0 test asserts exactly that.
  - It is reachable from `main`, so `PATTERN-test-only-code` is met.
  - `serveopts_test.go`'s file header was updated to name the new case.
- **`TestBoardServeScenario` renamed to `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt`, and `scenarioVerbWait` to `openVerbWait`**. Covered.
  - No Go, gate or yaml file references the old names.
  - The remaining mentions are in measurement reports and dated bench reviews under `docs/research/` and `docs/benchmarks/`: `test-time-measure-2026-11-27`, `septim-gate-bench`, `weaver-bench`, `test-redundancy.md`, and the remeasure report's own tables and lines 377-378. Each records one past run, which the prose rule's measurement-report exception allows to go stale.
  - The study's acted-on status moved to its preamble and README index entry, as `PATTERN-research-preamble` asks. Both are updated in the diff.
- **`hubforge.NewHub` replaced by `CopyHub(Shape{Anchor: "."})`** in the boardcli tier1 test. Covered.
  - It uses the same shape as `accountlisting_integration_test.go:30`, so the template is shared, as the change description claims.
  - The file is tier1, so `PATTERN-test-speed`'s ban on hubforge in tier0 files does not apply.
- **`finalizeDone(task)` pulled out of `childLanded`** (`internal/pairteardown/claim.go:120-143`). Covered.
  - `childLanded`'s only caller is the `t.landed` seam at `teardown.go:256`, and its signature is unchanged.
  - The tier0 fake `childLanded` in `teardown_test.go` is untouched.
  - The doc comment that moved to `finalizeDone` is still accurate.
- **`TestClaimReads` in `claim_test.go`** (tier0). Covered.
  - The file uses no `exec`, `gitexec`, hubforge or lymbin, only `locationkit` and temp dirs, so it meets the tier0 no-spawn rule.
  - `new(expr)` compiles because `go.mod` declares go 1.26.
- **pairteardown integration test reshaped** (`liveHub`, `runSteps`, `removeFile`, `requireUntouched`; `boardStatus` and the `loomshed` import removed). Covered.
  - Nothing in the package references `boardStatus` or `requireStrandLive` any more.
  - `writeStatus` stays, because `removalseams_integration_test.go:50`, `handover_integration_test.go:241` and `runread_integration_test.go:41/115/155` still call it.
  - `holdBoardEntry` is still used (`teardown_integration_test.go:323`).
  - The file header was rewritten to describe the three tests.
- **Commit messages and departures:** the range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for a test split.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Stencil wording:** the diff changes no stencil.

**Findings:** none.

**Tool calls:**
1. Searched the tree's Go, md and yaml files for the old test and helper names (`TestRun_TeardownScenario`, `TestBoardServeScenario`, `scenarioVerbWait`, `requireStrandLive`, `boardStatus(`). My context had no search for references outside the diff.

I created no throwaway repository.
