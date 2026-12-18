---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shedengine/reroute.go:75
    summary: The reroute-cap halt still flattens its Stuck producer's reason to one line and sets no HaltReport, so its halt note stays one run-on line, against the goal's keep-the-line-structure point.
    fix: "In `rerouteStuck`'s at-cap branch (internal/shedengine/reroute.go:70-75), keep `reason` as built (one line, persisted). When `strings.TrimSpace(output.Reason)` is non-empty, also build a report that opens with the halt and its way forward on one line, `fmt.Sprintf(\"%s: %s rerouted to %s %d times since its last done; way forward: %s\", ReasonRerouteCapReached, def.Name, def.OnReroute, count, s.rerouteCapWayForward())`, followed by a blank line and the trimmed reason whole. Set it as `HaltReport` on the returned StepResult; Run already copies HaltReport into Result (run.go:589). Update the `StepResult.HaltReport` doc (run.go:128-131) and the `Result.HaltReport` doc (shed.go:115-117) so they name the reroute-cap halt as a third case. In TestRun_RerouteCapHaltsOnFourthRerouteAndResumeGrantsThreeMore (internal/shedengine/reroute_test.go:101), give the rerouting producer a multi-line reason and assert the exact HaltReport and the one-line Reason."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The change description calls the door two-way, but the diff changes what the status file's history entry reason may hold (line breaks), a record another binary reads, which the summary spec makes one-way.
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the `**Door:**` line to `one-way`. The summary's own design-decision bullet already states the reason: an older binary reading such an entry quotes it into its own budget halt reason with the breaks in place."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/verifygate.go:433
    summary: logTail returns an empty string when the log ends in one line longer than verifyLogTailBytes followed by a newline, so the verdict then quotes neither a tail nor the failure lines, where before it quoted the last 4096 bytes.
    fix: "In `logTail`, move the cut to the next line start only when a line break follows the cut and is not the log's final byte: change the condition to `if next := bytes.IndexByte(log[cut:], '\\n'); next >= 0 && cut+next+1 < len(log)`. Then the cut stays a byte cut when the log's last line alone spans the window. Add a row to TestVerifyFailureFindings whose log is one 5000-byte line ending in `\\n`, and assert that the `Log tail:` section is present."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Design decisions
    summary: "The summary claims no `...` cut of the issue's kind sits on the halt note's path, yet gatecli's capLine cuts each failure-report line in the gate log to 300 bytes with `...`, and the note quotes that log."
    fix: "In _lym/landing/summary.md's `## Design decisions`, replace the bullet that opens \"The issue's quote also shows a test name cut with `...`\" with one saying that the cut comes from `capLine` in internal/gatecli/failurereport.go. `capLine` caps each line of the gate's failure report in the log at 300 bytes, and this change leaves that cap in place."
---

### [MEDIUM] Reroute-cap halt still flattens its producer's report

**Location:** `internal/shedengine/reroute.go:75`
**Issue:** The goal says "Keep the stop report's line structure when the halt note is written".
The diff builds that point for the bounce budget halt only.
The reroute-cap halt at `reroute.go:71` quotes `stuckReason(output.Reason)`, which calls `oneLine`, and its StepResult carries no `HaltReport`.
So `blockedReason` (`internal/loomcli/halt.go:93`) falls back to the one-line reason, and the halt note at `halt.go:176` and `arm.go:664` stays flattened for a producer's multi-line report.

### [MEDIUM] Merge danger door called two-way for a changed status record

**Location:** `_lym/landing/summary.md#Merge danger`
**Issue:** `HistoryEntry.Reason` in the status file now holds line breaks (`run.go:456-457`, doc at `status.go:189-190`).
The summary itself says an older binary reading such an entry quotes it, breaks included, into its own budget halt reason, which that binary persists as the status error.
A revert leaves those entries in place in running runs' status files.
`loom-final-summary-spec.md` says the door "is one-way for a record or board format another binary reads".
The blast radius `shedengine` covers the status file and halt reasons, so it stands.

### [LOW] logTail empties on a final line longer than the window

**Location:** `internal/loomshed/verifygate.go:433`
**Issue:** Take a log whose last line, ending in `\n`, is longer than `verifyLogTailBytes`.
The cut lands inside that line, and `IndexByte` finds only the final `\n`, so `cut` becomes `len(log)` and `TrimSpace` returns "".
`verifyFailureFindings` renders failure lines only inside `tail != ""` (`verifygate.go:408-411`), so it then quotes nothing after the log path.
The code before the change quoted the last 4096 bytes.
This is rare: the gate's own lines are capped at 300 bytes.

### [LOW] Summary misplaces the `...` cut the issue quotes

**Location:** `_lym/landing/summary.md#Design decisions`
**Issue:** The issue's quote cuts `TestAReleaseOfTheServersMachineInstallsOnTheMachi...` inside a budget-finding line.
`capLine` (`internal/gatecli/failurereport.go:500-509`, used at lines 347 and 365) caps each failure-report line at 300 bytes with `...`.
That line is written to the gate log, which the note quotes through the log tail and the new failure lines.
The summary's claim that no cut of that kind sits on the halt note's path in the current code is therefore inaccurate.
The goal asks nothing of that cap, so only the claim is at fault.

## Rejected

- code-correctness F2 (failure lines duplicated in the tail): the goal asks to put the failure lines ahead of the passing-test tail, and the tail stays a verbatim log end. Quoting the closing line in both places is no defect; it settles the focus question as not a defect.
- Root cause of the issue's halt note: the issue's note is a Code-Bouncer `bounce-budget-exhausted` halt. The cause was the routed Stuck's reason collapsed by `oneLine` on its history entry, with no `HaltReport` set. Both are fixed at their source (`run.go:456`, `budgetHaltReason`), and `haltnote.Render` fences the reason with its lines kept, so no finding.
- Restore stop path (`run.go:564`, `restoreUnderRunLock`) sets no HaltReport: its reason is lym's own one-line precondition text, not a producer report, so there is nothing multi-line to keep.
- Uncovered BudgetOnly branch of `failureLines`: breaking it only duplicates text the lead already names. It guards nothing critical, so the test-economy rule asks for no row.
