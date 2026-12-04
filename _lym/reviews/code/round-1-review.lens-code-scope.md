```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the decision that asks for it.

**Decisions**
- **G1, Goal "Idea":** make the test skip, or assert the host correctly, when the gate reruns it on this machine because the farm lacks `dotnet`. The added entry overrides this.
- **A1, Added after Discussion "No test seam":** keep the assertion. The failure report prints the gate call's output and the farm attempt's record, as the sibling test prints its gate output. Add no skip for an outer rerun.

**Changes**
- **C1, failure report** (`internal/gatecli/farmdotnetumask_integration_linux_test.go:28`, `:33-35`): keeps `out` from `rig.gate`. The `t.Errorf` now prints `rig.records(t)` and `out`, and the assertion condition is unchanged. Traces to A1.
- **C2, comment** (`farmdotnetumask_integration_linux_test.go:30`): says why records and output are printed. Forced by C1.

**Per decision**
- **G1:** A1 settles it. A1 wins where it differs from G1, and it rules out the skip and keeps the assertion. C1 builds A1's form of G1. Not a gap.
- **A1:** C1 builds it. "Keeps the assertion": the condition is unchanged at line 31. "Prints gate output": yes. "Farm attempt's record": `rig.records(t)` lists every record the call wrote, so it holds the farm attempt's record when `runFarm` wrote one (`farmroute.go:274`). "No skip": none added. Only partly built on one path; see F1.

**Findings**

- **F1.** Severity: LOW. Class: scope. Location: `internal/gatecli/farmdotnetumask_integration_linux_test.go:28`.
  - Summary: the new report covers only an exit-0 run, so A1's ask to print the farm attempt's record is unmet when the gate exits non-zero.
  - Evidence: when the call does not exit 0, `dotnetFarmRig.gate` fails the test inside the helper with `t.Fatalf` (`internal/gatecli/farmdotnet_integration_linux_test.go`, the `gate` closure in `newDotnetFarmRig`). That message prints the gate output but no run records. A farm attempt rerun on this machine whose rerun fails therefore never reaches the new report, and the farm attempt's record is never printed.
  - Fix: in this test, print `rig.records(t)` on a non-zero exit as well. One way is to call `rig.farmRig.gate` directly and assert the exit code in the test. Do not widen the shared helper's contract unless the sibling test needs it too.

No other scope findings. The diff touches no file outside `internal/gatecli`, and the range has no `Pattern-Departure:` trailer.

Tool calls: none.
Throwaway repositories created: none.
