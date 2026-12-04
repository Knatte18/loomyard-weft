---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmdotnet_integration_linux_test.go#newDotnetFarmRig
    summary: A gate call that exits non-zero, such as a farm attempt rerun on this machine whose rerun fails, ends the test in the gate helper's Fatalf, which prints the gate output but no run record, so the farm attempt's record the added entry asks for is never printed on that path.
    fix: "In the `gate` closure of `newDotnetFarmRig` in internal/gatecli/farmdotnet_integration_linux_test.go, add the call's run records to the exit-code failure: change `t.Fatalf(\"gate test %q = exit %d, %v, %s; want exit %d\", args, code, err, out, want)` to `t.Fatalf(\"gate test %q = exit %d, %v, %s; want exit %d; the run records are %+v\", args, code, err, out, want, rig.records(t))`. `rig` there is the `*farmRig` the closure already captures, and its `records` method is in package gatecli. The sibling test's calls that expect exit 1 do not reach this branch, so their behaviour is unchanged."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:7
    summary: The change description says an empty Host with Rerun true means the farm attempt was rerun here, and its list of rerun causes names a refusal, which halts the call (farmroute.go:255-257, run.go:768-770), and omits a test skipped for a program not on the farm's PATH (farmroute.go:315-317); it also leaves out the second route to that record, a placement failure or fallback followed by retryTier's local rerun (run.go:633-666, tierrun.go:709), where no farm record exists.
    fix: "In _lym/landing/summary.md, replace the sentences from `This means the test farm's attempt ended` through `no verdict, low free space, a refusal, a resource shortage, a runner crash or a slice-pressure stop.` with: `Such a record comes from one of two routes. The test farm's attempt ended in a way the gate reruns on this machine: no verdict, low free space, a resource shortage, a runner crash, a slice-pressure stop, or a passing run that skipped a test for a program not on the farm's PATH. Or the call ran nothing on the farm and ran the tier here, where a shortage, crash or slice-pressure stop reran it.` Then change `the farm attempt's own record included` in the next paragraph to `the farm attempt's own record included when the farm ran one`."
---

### [LOW] Non-zero gate exit prints no run record

**Location:** `internal/gatecli/farmdotnet_integration_linux_test.go#newDotnetFarmRig`, reached from `internal/gatecli/farmdotnetumask_integration_linux_test.go:28`

**Issue:** The new report sits after `rig.gate`, which calls `t.Fatalf` when the exit code differs from 0. A farm attempt rerun here whose rerun fails exits 1, so the test ends in the helper. That message prints the gate output, which carries the rerun line, but no record. The farm attempt's record, which the added entry `No test seam` asks the failure report to print, never shows on that path. The code-scope lens reported the same gap.

### [LOW] Change description misstates the rerun causes and routes

**Location:** `_lym/landing/summary.md:7`

**Issue:** The description lists "a refusal" among the causes that rerun a farm attempt here. A refusal halts the call through `report`'s `output.Err` and reruns nothing. The description omits the tool-skip cause that `farmRerunCause` names last. It also presents a farm rerun as the only meaning of an empty `Host` with `Rerun:true`. A placement failure or a fallback before any farm attempt runs the tier here, and `retryTier` then writes the same shape of record with no farm record beside it.

## Rejected

- code-correctness finding 2, the new comment covering only the farm-rerun route: the comment is true of the route it names, and on the other route the printed records and the gate's `runs on this machine, not the farm` line still name the cause. The inaccurate claim lives in the change description and is filed there as F2.
- code-correctness finding 3, `rig.records(t)` evaluated inside the `Errorf` arguments: the helper read the same directory moments before, and a failing read reports its own cause; no realistic failure loses a diagnosis.
- code-scope F1: the same defect as F1, deduplicated into it.

## Focus departures

None; each directive was driven. Verdicts on the ones that end without a finding:

- Root-Cause trailer: the added entry `No test seam` says the changed test passes on the merge base and the run fixes no fault, only the failure report. The range removes no defect, so it owes no `Root-Cause:` trailer, and it carries none. Not a defect.
- Sibling comparison: `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` prints `out` in its host check, as the description says.
- No-skip reason: the test starts its own farm on this machine, so an outer move of the test does not change where its `--host farm` call runs. The claim holds.
- Merge danger: the diff changes one test's failure message and no record format, setting, data or outward push. `two-way` with blast radius `gatecli` holds.
