```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's changed code (the umask farm test's failure branch) for correctness, case by case.

**Cases run**

1. **Gate exits 0, and the last record shows Host = farm, Passed 2, Failed 0.** The branch is not taken and the test passes. Correct.
2. **Gate exits 0 after `runFarm` finds a rerun cause and reruns on this machine.** Covers no verdict, low free space, shortage, crash, slice-pressure and tool skip. `runFarm` writes the farm attempt's record with `WaitStart` = `wait.start` (farmroute.go:274-276). `report` gives the rerun's record the later `rerunWait.start` (run.go:781-783), so `rig.records(t)` lists the farm attempt's record before the rerun's. `out` holds the line `gate test: tier0 <cause>; running it once more on this machine` (farmroute.go:277, 359). The branch prints both records and that line. Correct.
3. **Gate exits 0, and the farm is never attempted.** Placement fails (farmchoice.go:83-88) or the attempt falls back (farmroute.go:252-253). The tier then runs locally, and `retryTier` reruns it with `Rerun = true` (run.go:633-666, tierrun.go:709). No farm-attempt record exists. `records` holds the first local record and the rerun record, and `out` holds `runs on this machine, not the farm: <cause>` (run.go:648) plus the retry line. The report still names the cause, but the new comment's premise, that a farm attempt keeps its own record, does not hold on this path. Finding 2.
4. **Gate exits non-zero**, for example when the farm attempt is rerun locally and the rerun fails. `dotnetFarmRig.gate` calls `t.Fatalf` first (farmdotnet_integration_linux_test.go:196-198). That prints `out` but never the run records, so the farm attempt's record is not printed and the new report is never reached. Finding 1.
5. **`rig.records(t)` fails while the failure message is built.** It runs as an argument to `Errorf`, so its `t.Fatal` (farmrun_integration_linux_test.go:295-297) fires first. The assertion's message and the gate output are then lost, and only the read error shows. Finding 3.
6. **Empty records slice.** The helper's `records[len(records)-1]` would panic before the diff's code runs. The cause is in the helper's existing code, not the diff, so no finding.
7. **Ordering of the "last" record.** The helper's `record` and the printed `records` come from the same sort. They match because the gate has exited before either read. Correct.

**Findings**

1. **LOW, design.** Location: `internal/gatecli/farmdotnetumask_integration_linux_test.go:28` together with the `gate` helper at `internal/gatecli/farmdotnet_integration_linux_test.go:196-198`.
   - Summary: when the gate call exits non-zero (the farm attempt is rerun locally and the rerun fails), the helper's `Fatalf` ends the test before the new report runs. The farm attempt's record, which the added entry asks the failure report to print, is never printed on that path; only the gate output is.
   - Evidence: farmdotnet_integration_linux_test.go:196-198; farmroute.go:274-277.
2. **LOW, consistency.** Location: `internal/gatecli/farmdotnetumask_integration_linux_test.go:12` of the diff (the new comment above the `if`).
   - Summary: the comment says a farm attempt the gate reruns on this machine keeps its own record. The other route to an empty `Host` with `Rerun:true` has no farm attempt at all: a failed placement or fallback followed by `retryTier`'s local rerun. On that route the printed records hold no farm record, so the comment covers only one of the two routes the report serves.
   - Evidence: run.go:633-666; tierrun.go:709; farmchoice.go:83-88.
3. **NIT, design.** Location: `internal/gatecli/farmdotnetumask_integration_linux_test.go:32-33`.
   - Summary: `rig.records(t)` is evaluated inside the `Errorf` arguments. If it fails, its `t.Fatal` runs before `Errorf`, which drops both the assertion message and the gate output. Reading the records before the `Errorf` call, or not failing on the read, would keep them.
   - Evidence: farmrun_integration_linux_test.go:292-297.

I made no tool calls and created no throwaway repository.
