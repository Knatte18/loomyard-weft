```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the issue #505 board entry.

**Decisions.** The record has no `Added after Discussion` entries, so the goal points of the entry's "What to do" are the only decisions:
- **G1:** keep the stop report's line structure when the halt note is written.
- **G2:** cut a log tail at a line boundary.
- **G3:** put the failure lines (budget findings, failed runs) ahead of the passing-test tail.

**Per change:**
- **C1, `logTail` cuts at a line boundary** (`internal/loomshed/verifygate.go`): traces to G2. The red-first gate's tail at `redfirstgate.go:276` shares the function, which is in scope under the same goal.
- **C2, `failureLines` and the `Failure lines:` section ahead of the tail** (`verifygate.go`): traces to G3.
- **C3, the routed Stuck's history `Reason` keeps its line breaks; `budgetHaltReason` and `routedInStuck` set `HaltReport` at a bounce budget halt** (`internal/shedengine/run.go`): traces to G1.
- **C4, doc comment edits** in `shed.go` (`Result.HaltReport`), `run.go` (`StepResult.HaltReport`), `status.go` (`HistoryEntry.Reason`) and `doc.go`: forced by C3, whose changed contracts made these comments stale.
- **C5, test edits** in `verifygate_test.go` (the new row and the doc comment) and `run_routing_test.go` (`wantReport` and the multi-line `fixReason`): forced by C1, C2 and C3.
- No change lacks a decision and no `Pattern-Departure:` trailer is needed, so the diff adds no unrequested scope.

**Per decision:**
- **G1:** built by C3, for the bounce budget halt only. The finding below covers a second blocked-halt path it leaves out.
- **G2:** built by C1.
- **G3:** built by C2.

**Findings**

1. **Severity:** MEDIUM
   **Class:** scope
   **Location:** `internal/shedengine/reroute.go:71`
   **Summary:** G1 is only partly built. A reroute-cap halt still collapses the Stuck producer's reason to one line and sets no `HaltReport`, so its halt note stays one run-on line.
   - **Evidence:** `reroute.go:71` builds the halt reason with `stuckReason(output.Reason)`, and `stuckReason` (`run.go:51-57`) calls `oneLine`. The `StepResult` returned at `reroute.go:75` carries no `HaltReport`.
   - **What reaches the note:** `blockedReason` (`internal/loomcli/halt.go:93-98`) falls back to the one-line `Reason`, and `loomPostRun` (`arm.go:664`) and `loomAfterStep` (`halt.go:176`) write that into the halt note.
   - **What G1 asks:** the goal does not limit itself to the bounce budget halt the issue happened to quote. Its wording is "Keep the stop report's line structure when the halt note is written".
   - **Possible fix:** set `HaltReport` on the reroute-cap halt the same way `budgetHaltReason` does. Alternatively, defer this path as a follow-up note and say so in the change description.

Tool calls:
1. Read `stuckReason`, `restoreUnderRunLock` and the reroute-cap halt in `reroute.go`, to check whether other blocked-halt paths that write a halt note still flatten the producer's reason. The reading manifest did not include those functions.

No throwaway repositories created.
