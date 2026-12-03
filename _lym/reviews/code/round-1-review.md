---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/counters.go:101
    summary: missingToolSkip misses the skip wordings `not found on PATH`, `not found in PATH` and `no <program> found on PATH` that the repository's own tier-2 and tier-3 tmux, sh and bash tests print, so such a skip is neither rerun locally nor kept off green, and the change description's claim that the pattern covers the repository's forms is false
    fix: "In internal/gatecli/counters.go change missingToolSkip to `\\bnot (?:found )?(?:on|in) PATH\\b|\\bno \\S+ (?:binary |program |found )?on PATH\\b`, and update its doc comment's examples to include `tmux not found on PATH` and `no bash found on PATH`. Update the matching sentence in internal/gatecli/doc.go (the line saying a test skips so when a line says the program is `not on PATH` or `no <program> on PATH`) to name the added forms. In the existing TestCounters tool-skip row (internal/gatecli/counters_test.go), add a third test that skips with `    c_test.go:5: tmux not found on PATH; set LYM_LOOM_TMUX to override` and expect it in wantToolSkips. Then _lym/landing/summary.md's sentence on the forms the repository's tests print holds. Unverified: that the widened row fails against the old pattern, which it should since the old pattern has no `found` alternative."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:308
    summary: farmRerunCause reruns a farm attempt with a tool skip even when it also has failing tests or timed out, so the farm's real failures leave the failure report and a farm-only failure, the case of issue 385, can turn into a local pass, and a timed-out attempt spends its timeout again
    fix: "In farmRerunCause, return the tool-skip cause only when the attempt has no other verdict against it: change the condition to `len(result.toolSkips) > 0 && result.record.ExitCode == 0 && !result.record.TimedOut`. A failed or timed-out farm attempt with tool skips then stands; report still prints toolSkipLine with the farm host and `--host local`, and its failures reach the failure report with the farm host. Add two rows to TestFarmRerunCause in internal/gatecli/farmroute_test.go: a result with a tool skip and `record: gateslot.RunRecord{ExitCode: 1, Failed: 1}` stands (empty cause), and one with a tool skip and `TimedOut: true, ExitCode: 1` stands. Update the farmroute.go runFarm doc line and the internal/gatecli/doc.go line saying a farm attempt with such a skip is rerun so they say a passing attempt."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/test_integration_test.go#TestGateTest_GreenRecordCarriesAndRecordsOnlyACleanLivePass
    summary: no test fails if a pass whose tests skipped for a missing program is recorded in the green record and carried by the next call, the board entry's core demand guarded at run.go:660 and set at run.go:805
    fix: "Extend TestGateTest_GreenRecordCarriesAndRecordsOnlyACleanLivePass in internal/gatecli/test_integration_test.go with one case: a tier whose command prints go-json events of a test that prints `    a_test.go:9: dotnet is not on PATH` and then skips, exiting 0. Assert the call exits 0, that no green entry is written for that tier, and that a second identical call runs the tier again instead of printing it as carried. Unverified: the exact fixture shape that test uses for its tier command; follow its existing cases."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/counters.go:452
    summary: the skip branch matches any of the test's first kept lines rather than its skip reason, so a reason printed after the kept-lines bound is missed and an earlier log line mentioning `not on PATH` makes a skip for another reason count as a tool skip
    fix: "In goJSONCounter, keep each in-flight test's latest non-status output line in a new map (set on every output event isStatusLine does not drop, deleted on pass, fail and skip), and on the skip event match missingToolSkip against that line alone instead of looping over c.testLines[key].lines. The `--- SKIP` line is a status line, so the latest kept line is the t.Skip reason. Add to the TestCounters tool-skip row a test that prints `git is not on PATH, falling back` and then skips with `needs tier1`, and expect it absent from wantToolSkips."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:397
    summary: toolSkipLine prints on a failed run too and still says `so its pass is not carried` when the run did not pass
    fix: "In toolSkipLine, take the run's exit code and say `so its pass is not carried` only when it is 0; for a failed run say `so those tests did not run` instead. Pass record.ExitCode from the call in report (internal/gatecli/run.go:786)."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: internal/gatecli/copies.go#mergeCopies
    summary: mergeCopies does not merge the copies' toolSkips, so a --copies run whose tests skipped for a missing program prints no tool-skip line and its findings omit the reason the board entry asks reported
    fix: "In mergeCopies, append each result's toolSkips to merged.toolSkips beside failures, causes and unparsed. A copies call gets no green record (greenForCall), so this changes only the printed line and runEnd.toolSkipped."
---

### [MEDIUM] The missing-program pattern misses the repository's own skip wordings

**Location:** `internal/gatecli/counters.go:101`

**Issue:** The pattern matches `not on PATH` and `no <program> [binary|program] on PATH`.
`tmux not found on PATH` (`internal/loomcli/smoke_test.go:72`, `internal/orchcli/smoke_cycle_test.go:192`, `internal/orchcli/smoke_live_test.go:67`, `internal/webstercli/cli_tmux_test.go:48`), `sh not found on PATH` (`internal/webstercli/smoke_test.go:94`), `tmux not found in PATH` (`internal/reedcli/smoke_test.go:64`) and `no bash found on PATH` (`internal/reedcli/smoke_test.go:217`) all slip through.
A tier-2 or tier-3 run on a farm host without tmux therefore passes green and is carried, which is the defect the board entry asks to remove.
The summary's claim that the pattern covers "the forms the repository's own tests print" is wrong for the same reason.

### [MEDIUM] A failed or timed-out farm attempt with a tool skip is rerun anyway

**Location:** `internal/gatecli/farmroute.go:308`

**Issue:** The rerun causes above this one hold back when a test failed ("with no failing test", "which judges no code").
The tool-skip cause has no such guard.
A farm attempt with real failures and one tool skip has its record written, and its failures never reach the failure report.
The local rerun's verdict replaces it, so a failure seen only on the farm turns into a local pass that is recorded green.
A timed-out attempt is rerun at full length.

### [MEDIUM] No test pins that a tool-skipped pass stays off the green record

**Location:** `internal/gatecli/test_integration_test.go#TestGateTest_GreenRecordCarriesAndRecordsOnlyACleanLivePass`

**Issue:** `runGreenAware`'s `!end.toolSkipped` guard and `report`'s `toolSkipped` assignment are the change's protection against carrying unverified code.
Removing either leaves every test green: `TestGreenRunRecordPass` calls `recordPass` directly, and the call-level carry test has no tool-skip case.

### [LOW] Skip detection reads any kept line rather than the skip reason

**Location:** `internal/gatecli/counters.go:452`

**Issue:** `keptLines.add` keeps only the first `failureKeptLines` lines (80), so a reason printed after a verbose test's 80th line is dropped.
Any earlier line naming a program "not on PATH" marks a skip for an unrelated reason as a tool skip, which forces a needless local rerun.

### [LOW] The tool-skip line claims a pass on a failed run

**Location:** `internal/gatecli/farmroute.go:397`

**Issue:** `report` prints `toolSkipLine` whenever `result.toolSkips` is non-empty, exit code regardless.
On exit 1 the line still reads "so its pass is not carried".

### [LOW] A copies run drops its tool skips

**Location:** `internal/gatecli/copies.go#mergeCopies`

**Issue:** `mergeCopies` folds failures, causes and unparsed lines but not `toolSkips`, so `report` prints no tool-skip line for a `--copies` call.
`greenForCall` gives a copies call no green record, so nothing is carried; the gap is the missing report the board entry asks for.

## Rejected

- code-correctness finding 1 at MEDIUM, that a copies run's pass is recorded green: `greenForCall` (`internal/gatecli/copies.go:42`) gives a copies call no green record, so no pass is recorded. The remaining gap, the missing skip line, is kept as F6 at LOW.
- code-scope F1 duplicates F1 and is merged into it.
- code-affected-set finding 1, `docs/gate-farm.md:160`: that sentence states which settings a run on the caller's machine keeps, and it already listed only the no-verdict rerun before this diff. The diff leaves it no less true.
- code-affected-set finding 2, the old-form summary line in `internal/gateslot/startedlines_test.go:36`: the row checks that `ParseStartedLines` skips any line that is not a started line. Any such line serves, so the fixture is not wrong.
- Merge danger: `two-way` holds. The summary line's readers match `tier(\d+) .* discovered`, the failure-report readers cut before the added text, and no record or config format changes. Blast radius `gate` covers the gate and its farm runner.
