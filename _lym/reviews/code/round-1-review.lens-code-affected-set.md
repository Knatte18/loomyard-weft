```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set: for each output, field, doc and behaviour the diff changes, I looked for everything that reads or asserts it, and for any member the diff leaves wrong.

**Per change, the affected set and whether it is covered**

1. **`logTail` now cuts at a line boundary** (`internal/loomshed/verifygate.go`).
   - Callers: `verifyFailureFindings` and `redFirstFailure` (`internal/loomshed/redfirstgate.go:276`). Both are covered: their rendered text says "Log tail" and nothing about a byte cut. The summary's claim that the red-first gate's tail shares the same cut holds.
   - Constant `verifyLogTailBytes`: its doc ("bounds how much of the verify log a failing verdict quotes", line 30) stays true.
   - Tests: the table rows in `verifygate_test.go` at lines 114 and 164 assert the "Log tail:" label and the last line, which the line cut leaves intact. Covered.
   - `docs/overview.md:1052` says "the log tail" generically. Still accurate.
   - No test depends on the old byte cut, and no other doc, stencil or spec describes it.

2. **New `failureLines` and the "Failure lines:" section** (`verifyFailureFindings`).
   - Doc comment updated in the diff.
   - The test's new row asserts the section and its order.
   - No other parser of the verify findings text matches "Log tail"/"Failure lines". A `git grep` of non-Go files found nothing.
   - `internal/runplan/verifyreport.go:244` has its own unrelated `Log tail:` format and is not affected.
   - Covered.

3. **`HistoryEntry.Reason` on a routed Stuck now keeps its line breaks** (`internal/shedengine/run.go`, doc in `status.go`).
   - The only reader of a history entry's `Reason` is `routedInStuck`.
   - `writeHaltNote` copies no `Reason` into `haltnote.Row` (`internal/loomcli/halt.go:82`).
   - Driver, relay, arbiterstop and viewcli read `status.Error`/`stop.Reason`, never the history `Reason`.
   - Status files written before the change decode a one-line reason, which `budgetHaltReason` quotes unchanged.
   - JSON key unchanged.
   - The `status.go` doc is updated. Covered.

4. **`Reason` on a StepResult that leaves the run running is now `oneLine(routedReason)`.** The one-line contract of `StepResult.Reason` (`run.go`, about line 125) still holds. Covered.

5. **Budget halt sets `HaltReport`** (`StepResult`/`Result`).
   - Consumers: `blockedReason` at `internal/loomcli/halt.go:176` and `arm.go:664`.
   - `haltnote.Render` puts `Reason` in a fence with its lines kept (`haltnote.go:72-74`), and `haltnote.Parse` keeps line breaks (`haltnote.go:141`).
   - `loomengine.ClassifyHalt` matches `HasPrefix(reason, ReasonBounceBudgetExhausted)` (`anomaly.go:117`). The report opens with that prefix, so `budget-exhausted` is still classified.
   - `sheddriver` (`driverules.go:437`) and `arbiterstop` (`arbiterstop.go:188`) read the one-line `Reason`/`Error`, which is unchanged.
   - No other shed reads `HaltReport`.
   - Docs: `shed.go`, `run.go` and `doc.go:21` are updated. `doc.go:73-74` describes only the own-row Stuck halt and stays true.
   - Tests: `run_routing_test.go` asserts the new report; `step_test.go:566` covers the own-row report and is unchanged.
   - Covered.

6. **`routedInCause` renamed to `routedInStuck`, with a new `budgetHaltReason`.** No remaining caller of the old name. The doc comments open with the new names. Covered.

7. **Repository rules.**
   - `PATTERN-file-length`: `verifygate.go` is 528 lines and `run.go` is 896, both under 1000.
   - No PATTERN entry or `pattern/` background describes the changed texts, and the directive declares no PATTERN changes.
   - No stencil or spec names "routed here stuck", "Log tail:" or "Failure lines:".
   - Commit messages: both carry `Root-Cause:`, neither carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and no check was loosened.

**Findings:** none. Every member of the affected set I found is covered by the diff or left correct by it.

No throwaway repository was created.

**Tool calls**
1. `doc.go:66-80`, a grep for "Log tail"/"Failure lines" across code and docs, and a grep for "routed here stuck"/"one-line reason"/`HaltReport` across the repository: to find docs and tests outside the diff that read the changed outputs.
2. A grep for `.Reason` in files that read `RoutedTo`, and for history-entry `Reason` readers: to confirm no reader of `HistoryEntry.Reason` beyond `routedInStuck`.
3. `wc -l` on the two changed production files, plus a doc grep for log-tail wording: to check `PATTERN-file-length` and doc mentions.
4. A `git grep` of non-Go files for the changed strings: to rule out stencils and specs.
5. A grep of loomshed's `doc.go`, `redfirstgate.go` and `redfirstgate_test.go` for tail wording: to check the red-first side of the shared `logTail`.
6. `redfirstgate.go:230-250`: to read the red-first renderer's doc comment against the new tail cut.
