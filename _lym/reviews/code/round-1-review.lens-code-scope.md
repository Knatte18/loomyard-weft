```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points that ask for it (lens code-scope).

**Decisions**

The answer key is the decision record alone. It has no `Added after Discussion` entries.

- **G1 (#555):** under `gate_host: farm`, `Darn-Write` and `Code-Burler-Fix` wait for the farm and run the gate again by themselves, within a bound, before escalating.
- **G2 (#562, first bullet):** a budget finding in the reason stays whole, or is cut at a clause boundary and names its log.
- **G3 (#562, second bullet):** a `Darn-Write` reason gives one way forward.

**Per change**

| Change | Traces to |
|---|---|
| `verifytree/farmwait.go`, `Site.FarmWait`, the loop in `Verify` | G1 |
| `NewVerifyGate` `farmWait` parameter, and `verifytree.NewFarmWait()` for the `verify` gate in `entries_gate.go` | G1, both named rows. It also reaches any other row with a `verify` gate, because the resolver is shared. |
| `NewRedFirstGate` `farmWait` and its wiring | G1. This gate is part of `Darn-Write`, and its Go run goes through `runTest`, whose closing line can be the farm fault line, so the row could halt there too. |
| nil wait for the guards gate and the run of failed tests alone | G1, as limits. Neither ends the row on a farm fault. |
| `GateResult.Waited`, the deadline move in `wait.go`, the sums in `rowgate.go` | Forced by G1. Without them the wait uses up the writer's timeout. |
| `Result.FarmWaited` and the `UnjudgedStop` wording | Forced by G1. The escalation text would otherwise not mention the wait. |
| `MarkerStateFarm` and the status note in `reviewstatus.go` | Forced by G1. The new wait needs a marker state, and the status line reads it. |
| `daemonwakeups_test.go`, `docs/gate-farm.md`, and the package docs of `verifytree`, `loomshed` and `shuttleengine` | Forced by G1 |
| `renderFailureReport` exempts budget findings from `capLine`, with `IsBudgetFindingLine` and its reuse in `WithoutBudgetLines` | G2 |
| `gateFailedReason` cuts at `Full log:`, with the shared `fullLogLead` | G2 and G3. The quoted log held a cut copy of the finding and a second way forward. It also reaches the other `MultiLLM` rows through the shared function. |
| `darnwrite.go` constants and the choice of resume text, plus its doc | G3 |
| New rows, changed call sites and the renamed crash test | Forced by the change each one covers |

**Per decision**

- **G1:** built by the wait, its two gate wirings, the deadline move and the status state. The refusal quoted in the goal is covered: `failPlacement` marks a run no peer can take as `farmFault` (`internal/gatecli/farmchoice.go`, the returned `placement`), and `closingLine` then prints the farm fault line that `Verify` waits on (`internal/gatecli/closing.go`). The bound is `farmWaitLimit`.
- **G2:** built by the `capLine` exemption and the `gateFailedReason` cut.
- **G3:** built by the `darnwrite.go` choice and the `gateFailedReason` cut.

No change traces to no decision, and no decision is left unbuilt. The range has no `Pattern-Departure:` trailer, and I found no difference that needs one.

**Findings:** none.

**Outside my lens:** `contracts/specs/loom-status-spec.md:198` describes the slot-wait note. Whether it should also describe the new farm-wait note belongs to code-affected-set.

**Tool calls** (no throwaway repository created)

1. `internal/gatecli/farmfault.go` and a search for `farmFault`: my context lacked whether the refusal quoted in the goal produces the farm fault line.
2. Searches in `redfirst.go` for farm handling and across `internal` for caps on reason length: my context lacked whether another cap cuts a reason for G2. The names I searched for showed none on these two rows' reasons.
3. `redfirst.go`, the end of `failPlacement` in `farmchoice.go`, and `closingLine` in `closing.go`: my context lacked whether the red-first call can end on a farm fault.
