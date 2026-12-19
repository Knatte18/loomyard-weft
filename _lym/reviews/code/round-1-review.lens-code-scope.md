```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the board entry's goal points.

**Decisions** (the board entry's `## Goal`, `## Measure` and `## Limits`; the record has no `Added after Discussion` entries):
- G1: bring `internal/gatecli` under the 60 s package budget by sharing a costly step once per test binary, or by folding repeating tests into one broad test.
- M1: start from `lym gate report`'s slowest tests and `package_costs` for the package, and state before and after figures in the change description.
- L1: every test keeps what it proves.
- L2: fewer, broader tests, with no test function added.

**Per change:**
- C1, the once-per-binary dotnet probe (`dotnetfixture_integration_test.go`: `dotnetProbe`, `requireDotnetTestPackages`, `probeDotnetTestPackages`). Traces to G1, sharing a costly step once per binary.
- C2, the umask test folded into the package farm test. It deletes `farmdotnetumask_integration_linux_test.go`, adds `rig.serverUmask = "077"` and edits the doc and header comments of `farmdotnet_integration_linux_test.go`. Traces to G1 and L2. The comment edits are forced by the fold.
- C3, `TestGateTest_DotnetBuildStep` becoming the method `dotnetBuildSteps`, called last in `TestGateTest_FailureAndObserverFlows`, with that test's doc updated (`scopes_integration_test.go`). Traces to G1 and L2. The doc edit is forced by the fold.
- No change lacks a trace.

**Per decision:**
- G1: built by C1, C2 and C3.
- L2: built by C2 and C3. No test function is added, and one is removed.
- L1: built by none on its own. It is a limit on C1–C3 and the other lenses judge it.
- M1: built only in part, by the change description (see F1).

**Findings**

F1
- Severity: MEDIUM
- Class: scope
- Location: `_lym/landing/summary.md`, `## Figures`
- Summary: M1 asks for before and after figures from `lym gate report`'s slowest tests and `package_costs`. The description gives before and after only from single-package `go test` lines and wall times. Its only `package_costs` figure (75.2 s user, 24.1 s system) is a before figure from an older record, with no after figure.
- Evidence: `lym gate report --slug gatecli-test-cost-cut` reports the after cost (13:32:53 on septim, tier 2) as 106.577 s user and 39.221 s system, which is above the cited before figure. The tier runs of the same two calls show 211.5 cpu_seconds at 13:25:50 and 145.8 at 13:32:53. The description states neither the after `package_costs` figure nor these comparable before and after costs. `slowest_tests` is empty for the slug, and the description does not say so.
- Fix: replace or add the `package_costs` figures for `internal/gatecli`, before and after, from the same two calls (13:25:50 and 13:32:53, tier 2, septim), and drop the unpaired older before figure.

Tool calls: none. Every figure used was already in context from the handler's `lym gate report` reads. No throwaway repository was created.
