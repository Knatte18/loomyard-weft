---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/loomshed/redfirstrules_test.go:46
    summary: "TestDecideRedFirstRun hand-builds verifytree.Result for its unjudged and runner-crash rows, which PATTERN-test-stand-ins and D2 forbid"
    fix: "In internal/loomshed/redfirstrules_test.go, build the two unjudged rows from the package's own facts (start from failed(exitCode) and set unjudged = true), and delete the row named a runner crash and both uses of verifytree.Result. To keep the mapping from a crashed run to unjudged held through the real verifytree, add one row to TestRedFirstGate_GitCases in internal/loomshed/redfirstgate_test.go: have the check command print a log file the row can write before it exits (empty by default), write gateslot.RunnerCrashLine there, exit 5, and assert a failed, terminal, not pending answer. That table's loop rejects every Terminal answer today, so it needs a wantTerminal step field. Unverified by this review: that the new row fails once redFirstRunFactsOf drops the unjudged field."
    origin: handler
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/shedadapters/bouncerdecisionrules_test.go:13
    summary: "D2 wants a row per branch, but TestDecideDecisionRoute has none for four pass branches and TestDecideSoftCap none for a previous decision that is no recorded continue"
    fix: "Add rows to TestDecideDecisionRoute, each wanting decisionRoutePass: findingCount = 0; cause = EscalationBudget with escalated true; decisionErr set with escalated false; settled = true on the pending accept. Add one row to TestDecideSoftCap in internal/shedadapters/bouncercaprules_test.go with previousExists = false and previousKeys holding the key a, wanting softCapAutoContinue."
    origin: handler
  - id: F3
    severity: MEDIUM
    class: design
    location: internal/shedengine/step_test.go#TestStep_ResumeFromHaltedStates
    summary: "The cut removed TestState_Valid, and no shedengine test now shows that a cancelled status file passes the read gate"
    fix: "Add a row to TestStep_ResumeFromHaltedStates with state StateCancelled, resumedBy orch, and an empty wantBy and wantPending, so a Step over a cancelled seed must read it and finish. In _lym/landing/test-cut-figures.md, name that row beside TestRun_UnrecognisedState as the holder of TestState_Valid. Unverified: that the table's other assertions hold for a cancelled seed, and that the row fails once StateCancelled leaves State.valid."
    origin: handler
  - id: F4
    severity: LOW
    class: scope
    location: _lym/landing/test-cut-figures.md:32
    summary: "The Deleted tests lists omit the tests the fold cards removed, so D5's per-test holder is missing for them"
    fix: "Under each package's section of Deleted tests, add one line per omitted test naming the row, table or flow that holds its rule now. loomshed: the three TestRedFirstGate_ tests removed for TestRedFirstGate_GitCases and the pure red-first tables, TestUndoCleanGate, TestVerifyGate_Scenario, TestVerifyGate_RoundScenario. shedrecipe: every removed TestResolveGateSpec_* test, TestEveryEntry_RejectsUnknownConfigKey, TestGateCapableEntries_RejectLeftoverOldKeys. shedengine: TestOriginParentRunStatus_ReadsTheTakeover, TestUpstreamRunUnfinished. shedverbs: the five TestLoopIntegration_ process-tree tests folded into TestLoopIntegration_ProcessTree."
    origin: lens:code-scope
  - id: F5
    severity: LOW
    class: consistency
    location: _lym/landing/test-cut-figures.md:233
    summary: "The figures file names TestResumeWriteDue, a pure table, as the holder of TestStep_AwaitingStatusPassesReadGate, which drove the read gate"
    fix: "Name the StateAwaiting row of TestStep_ResumeFromHaltedStates as the holder on that line."
    origin: handler
  - id: F6
    severity: LOW
    class: consistency
    location: _lym/landing/test-cut-figures.md:32
    summary: "Whole tests deleted as past a branch row, a lower package's answer, a past finding or a wording pin carry no Loosened-Check trailer"
    fix: "On a new commit of this branch, add one Loosened-Check: <test> — <what is no longer asserted> — <measured cause> trailer for each deleted test whose assertions no kept test holds, using the package's test-line figure against its budget from the plan overview as the cause, as the existing trailers do. Start from the figures file's lines that name no holding test, among them: TestStep_NonStuckOutcomeIgnoresBudgetExempt, TestStep_VerdictsNeverClassify, TestHistoryEntry_MissingBudgetExemptDecodesAndCounts, TestHistoryEntry_FoldFieldsOmittedWhenZero, TestStatus_JSONRoundTrip, TestRun_MalformedStatusFile, TestRun_UnknownTopLevelKeyBeforeRead, TestRun_UnconditionalRecall, TestLoopReadFailuresLogOncePerEpisode, TestStepCmd_TraceFileHoldsBoundaryRecords, TestBouncerEntry_ReportNameKeyRejected, TestSeed_OtherFailureDoesNotMatchErrSeedExists, TestSamplerSession_UnsetSeam, TestDriveNotices, TestTacklerPrompt. No trailer is on any commit of the range for these."
    origin: handler
  - id: F7
    severity: NIT
    class: consistency
    location: internal/shedverbs/step_test.go:1
    summary: "The file header leaves out the verb flow and the two rule tables the file now holds"
    fix: "Extend the header to say the file also holds the flow over run, step, status, pause and goto, and the tables of the failed-step refusal and the loop child's judgement."
    origin: lens:code-affected-set
  - id: F8
    severity: NIT
    class: consistency
    location: internal/shedengine/steprules_test.go:1
    summary: "Five new table-test files have no file header, and the new rule tables have no doc comment"
    fix: "Add a one to two line file header to internal/shedengine/steprules_test.go and resumerules_test.go and to internal/loomshed/implementerrules_test.go, reworkrules_test.go and redfirstrules_test.go. Add a one-line doc comment to each new TestDecide*, TestResume* and TestJudgeSnapshot and TestStepRefusal function that lacks one, in shedadapters, shedengine and shedverbs."
    origin: handler
  - id: F9
    severity: NIT
    class: consistency
    location: internal/shedadapters/bouncercaprules.go:23
    summary: "Several new step-constant groups have no introductory comment"
    fix: "Put a one-line comment above each uncommented const block of step or arm values in internal/shedadapters/bouncercaprules.go, bouncerdecisionrules.go, bouncerentryrules.go and outcomerules.go, and in internal/shedverbs/steprules.go and waitrules.go."
    origin: handler
  - id: F10
    severity: NIT
    class: consistency
    location: _lym/landing/test-cut-figures.md:139
    summary: "The shedrecipe section says 8098 test lines while the After table says 8107"
    fix: "Change the section's figure to 8107, the After table's figure for 032493c3d, or drop the sentence."
    origin: lens:code-affected-set
---

The production rule moves keep behaviour: the correctness lens and my own read of the moved code found the same reads, effects and error order on every path, the hard-cap retire and recorded-escalation replay included.
The findings are in the tests and in the run's record of the cut.
I ran no build or test; the verify gate owns those.

### [BLOCKING] A rule table hand-builds another module's result

**Location:** `internal/loomshed/redfirstrules_test.go:46`
**Issue:** The `unjudged` helper and the runner-crash row construct `verifytree.Result` values with `MemoryPressure` and `RunnerCrash` set.
`PATTERN-test-stand-ins` bars a test from hand-writing another module's output, and D2 says a row builds the package's own fact struct.
The constraint wins over card 28's row list.

### [MEDIUM] Two rule tables skip branches

**Location:** `internal/shedadapters/bouncerdecisionrules_test.go:13`
**Issue:** The D2 acceptance criterion asks for rows that reach each branch once.
`decideDecisionRoute` passes a round over on failed or empty findings, an unreadable or foreign escalation record, an unreadable decision file with no record, and a foreign or settled decision; no row reaches any of these.
`decideSoftCap`'s branch for a previous decision that is not a recorded continue has no row either.

### [MEDIUM] The read gate's cancelled state is held by nothing in the package

**Location:** `internal/shedengine/step_test.go`, `TestStep_ResumeFromHaltedStates`
**Issue:** `TestState_Valid` asserted that `cancelled` is a valid state.
Its named holder, `TestRun_UnrecognisedState`, covers rejection alone.
A search finds no `StateCancelled` in any `internal/shedengine` test, and the uses in other packages build records for teardown and views.
The state guards a run record.

### [LOW] The deleted-test list is incomplete

**Location:** `_lym/landing/test-cut-figures.md:32`
**Issue:** Tests removed by the flow and fold cards appear in no package's list, and the list is what the change description is to copy.

### [LOW] One named holder does not drive the deleted behaviour

**Location:** `_lym/landing/test-cut-figures.md:233`
**Issue:** The deleted test seeded an awaiting status and stepped it; the named table calls a pure function and reads no status.
`TestStep_ResumeFromHaltedStates` holds the behaviour.

### [LOW] Removed assertions without trailers

**Location:** `_lym/landing/test-cut-figures.md:32`
**Issue:** The rubric asks for a `Loosened-Check:` trailer with a measured cause for a removed assertion no other test holds.
The commits declare removed rows and subtests, but not the whole tests deleted for a reason other than a holding test.

### [NIT] Stale file header in the step tests

**Location:** `internal/shedverbs/step_test.go:1`
**Issue:** The header predates the flow and tables now in the file.

### [NIT] New test files and tables are undocumented

**Location:** `internal/shedengine/steprules_test.go:1`
**Issue:** The files share their directories with others, so the comment rules ask for a header, and the exported test functions for a doc comment.

### [NIT] Uncommented constant groups

**Location:** `internal/shedadapters/bouncercaprules.go:23`
**Issue:** The Go comment rules ask for one introductory comment on a group of related constants.

### [NIT] Two line counts for shedrecipe

**Location:** `_lym/landing/test-cut-figures.md:139`
**Issue:** The section's figure predates the last comment-wrap commit.
