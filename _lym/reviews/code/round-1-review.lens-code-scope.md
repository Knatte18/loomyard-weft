```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the committed diff to the decision record. The record has no `Added after Discussion` entries, so the goal points below are the whole scope.

**Decisions**
- G1: hold the farm in Linux to as many CPUs as in Windows while gaming mode is on with `--cpus`.
- G2: tell callers that count, so `{parallel}` and `GOMAXPROCS` match, unless the hub sets its own.
- G3: judge CPU seconds only when the farm had the CPUs it has when the baseline was measured.
- G4: where the farm cannot tell, a CPU rise is a finding only beside a count's rise.
- G5: record no CPU baseline from a farm held to fewer CPUs.
- G6: make the timeout-line test hold on a farm with few CPUs.

**Per change**

| Change | Traces to |
|---|---|
| `windowshost.go`: `Set-LinuxCpus`, `Update-LinuxCpus`, lift at the feed's end | G1 |
| `WindowsSetupRevision` 8, the root-call test exception, `PATTERN-gate-farm`, `docs/gate-farm.md`, `peerengine/doc.go`, `peercli/cli.go` help | forced by G1 |
| `farmwire.CPUs`, `LeaseAnswer.CPUs`, `currentCPUs`/`readCPUs`, `Options.CPUs`, `answerLease` | G2 |
| `farmThreads` in `runFarm`, with `rerunOnFarm` given the same count | G2; `tier_parallel` still wins in `farmTierRun` |
| `ParseCPUs` exported, its error text no longer naming Windows, `OnlineCPUsFile` | forced by G1 and G2 |
| `farmwire/doc.go`, including the `ProtocolVersion` exception, and `pairing_test.go` | forced by G2 and G3 |
| `RunResult.CPUs`, read before and after the run, and `RunRecord.FarmCPUs` | G3, G4, G5 |
| `CPUs.InWSL` | G4 |
| `TierBaseline.CPUCounts`, `foldCPU` replacing on another count, `Measurement.CPUs` | G3; the replacement is needed, or a farm whose count changed for good would never be judged again |
| `costHost.cpuBasis`, `overruns`, `confirmed`, `checkCosts`, `loneCPUNoticeLine` | G3, G4 |
| `costCount.timed`, which leaves sleep seconds out of the counts | G4; it fits "such as processes or git calls" |
| Held measurement sets no CPU time and no `Landed` entry | G5; the `Landed` part is forced, since that entry carries a CPU time |
| `budgetdoc.go`, `farmdoc.go`, gatecli and gateslot `doc.go`, `runlog.go`, `PATTERN-test-speed` | forced by G2 to G5 |
| `runnerStartAllowance` with its two test changes | G6 |

**Per decision**
- G1: built.
- G2: built, on the first attempt, the peer rerun and the budget re-run.
- G3: built, except for the finding below.
- G4: built, except for the finding below.
- G5: built, for every limit the farm can see.
- G6: built, through the server's overdue bound. The named test itself is unchanged.

No change is unrequested scope, and no decision is left without a change.

**Finding**

1. MEDIUM, class `design`, `internal/gateslot/baseline.go:327`.
   - **Summary:** `foldCPU` gives a kept CPU time the CPU count of a later, different measurement, which breaks G3 and G4.
   - **Case:** a baseline of 6 s names no CPUs, as every baseline from before this change does. A later landing measures 20 s on 24 CPUs. The 6 s stays and is stored with `cpu_counts` 24, though nothing says it was measured on 24.
   - **Effect:** a farm that is not in WSL is then judged on CPU time alone against it (`internal/gatecli/ratchet.go:51-60`). G4 asks for the count-beside rule there, since the baseline's CPUs are unknown. The field's own doc, "how many CPUs it had when its CPU time was measured" (`baseline.go:55`), is false for such an entry.
   - **Evidence:** `baseline.go:310` and `:327-329`, `ratchet.go:51-60`.
   - **Fix:** leave the count absent on a kept CPU time, or let the first counted measurement replace an uncounted CPU time together with its source.

Tool calls: none. Throwaway repositories created: none.
