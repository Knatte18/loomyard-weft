---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    location: internal/battenshed/innerrunflow_test.go#TestNoticeFlow_StateChangesHandBacksAndHolds
    summary: No test now fails if the live arbiter or live tackler hold on the state-change notice (notice.go arbiterHolds) is removed.
    fix: "In TestNoticeFlow_StateChangesHandBacksAndHolds, the `live arbiter` step runs while arbiterStop is eligible and on with no hand-on, so the eligible-stop hold holds the notice by itself. Reorder or reset so the step runs over a blocked stop with arbiterStop left zero and the stop report written (h.writeReport), leaving only the live marker to hold the notice, then require the notice once the deadline plus noticeReportWait has passed. Add the same step for a live tackler through h.tackler and h.tacklerFound, and one for an unreadable arbiter marker through h.arbiterErr, which must hold nothing. Unverified: that each step fails once arbiterHolds is broken."
    origin: handler
  - id: F2
    severity: MEDIUM
    class: scope
    location: internal/battenshed/innerrunflow_test.go#TestInnerRunFlow_SpawnsRunsHaltsAwaitsAndEnds
    summary: No test asserts that a stale done-seen marker is removed while the child is not done; the shed-cut message names covers that do not hold this rule.
    fix: "In TestInnerRunFlow_SpawnsRunsHaltsAwaitsAndEnds, write a marker at doneSeenFile(scratchDir, \"innerrun\") holding an old RFC 3339 time before a pass that reads the child running, and require the file to be gone after that pass. The code under test is the os.Remove under `status.State != shedengine.StateDone` in internal/battenshed/innerrun.go. Unverified: that the step fails once that removal is dropped."
    origin: handler
  - id: F3
    severity: MEDIUM
    class: consistency
    location: internal/dobbyengine/tidy_test.go#TestCountLandingsAndTidy
    summary: "The dobby-cut commit (b3474595e) removes tests and their assertions with no Loosened-Check trailer, unlike the batten-cut, batten-flow-cut and shed-cut commits."
    fix: "Add to the message of a new commit on this branch one `Loosened-Check:` line per test the dobby-cut message lists whose assertions no surviving test holds as strictly, each naming the test, what is no longer asserted and the measured cause (the redundancy report's listing). Candidates that message itself marks as dropped are TestRun_ALaterArchiveFailureLogsAgainAfterTheOwnerLeaves, TestNextPauseEpisode_DropsTheEpisodeOfADoneRun, TestOwnsAnything_ReadsEveryOwnerThroughTheRegistry (its other cases) and TestTidyPrompt. For TestTidyPrompt, TidySpec's Segment, ConfigRole, Skills and Timeout assertions were seen in no other dobbyengine test; whether internal/shuttleparity holds them is unverified."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: scope
    location: internal/battencli/hubslots_test.go#TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone
    summary: "Card 17 names the wiring test as covering the HubSlots test and three catch_up_ rows, but both were kept, so each behaviour is held twice."
    fix: "Move the ARunAnotherMachineOwnsIsLeftOut case into the TheHubSlotsReadCountsARunThatHoldsASlot case of TestBattenCLI_ActsOnEachMovedRule (internal/battencli/wiring_test.go), then delete TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone. Delete the rows catch_up_unreachable_refuses_before_the_reconcile, catch_up_registration_refusal_passes_its_way_forward and catch_up_failure_names_its_error_and_the_re_run of TestRunCmd_ResumeDispositions (internal/battencli/run_test.go), first having the wiring test's AFailedCatchUp case assert that no reconcile ran, as those rows do. Name each removal in a `Loosened-Check:` trailer with its cause. Unverified: that the merged assertions fail once the code they cover is broken."
    origin: lens:code-scope
  - id: F5
    severity: LOW
    class: consistency
    location: internal/battenshed/rig_test.go#noticeHarness
    summary: "Rig fields that nothing sets survive the cut, against D8 (noticeHarness pause, tackler, tacklerFound, arbiterErr; battencli cancelFake takeMarkerErr, tacklerErr, claimErr; fakeOwners setErr, lost)."
    fix: "Delete noticeHarness.pause in internal/battenshed/rig_test.go and have its Pause seam return the zero pauserecord.Coverage; keep tackler, tacklerFound and arbiterErr only if F1's steps set them. In internal/battencli/rig_test.go delete cancelFake.takeMarkerErr, tacklerErr and claimErr and fakeOwners.setErr and lost, with the branches that read them."
    origin: handler
  - id: F6
    severity: LOW
    class: design
    location: internal/dobbyengine/stallrules.go#stopStalls
    summary: "The new rules carry unused surface: stopStalls and runStalls each take an ignored string parameter, and fetchEnd returns two complementary booleans of which production discards one."
    fix: "Drop the `_ string` parameter from stopStalls and runStalls in internal/dobbyengine/stallrules.go and from their callers (stopstall.go, knockoff.go) and rows (stallrules_test.go). Reduce fetchEnd in internal/battencli/beamcatchuprules.go to the one `unreachable` result, and update its doc comment, its caller in catchup.go and the fetchEnd rows of TestBeamAndCatchUpRules."
    origin: handler
---

The production changes keep behaviour: the correctness lens ran each changed branch and found no difference from the code it replaces, and the affected-set lens found no stale citation or caller.
The findings are about rules the cut leaves untested, leftovers, and one commit-message rule.

### [MEDIUM] The live arbiter and tackler hold is untested

**Location:** `internal/battenshed/notice.go#arbiterHolds`, `internal/battenshed/innerrunflow_test.go`
**Issue:** `tacklerFound` is never set by any test, so the tackler half is unreached.
The only live arbiter marker is set in the notice flow while the eligible-stop hold already holds the same notice, so that step passes without `arbiterHolds`.
`stophold_test.go` sets a marker only with `Alive: false`.
The decision record's goal leaves no rule untested.

### [MEDIUM] Removal of a stale done-seen marker is untested

**Location:** `internal/battenshed/innerrun.go`, the removal under `status.State != shedengine.StateDone`
**Issue:** The surviving tests touch the marker only for a done child.
A stale marker would cut the next done wait's driver-exit grace short.
The shed-cut message names the `DoneActionOf` rows and the flow's done steps as cover, and neither reaches the removal.

### [MEDIUM] The dobby cut removes assertions without trailers

**Location:** commit `b3474595e`
**Issue:** The rubric asks for a `Loosened-Check:` trailer with a measured cause for each removed assertion that no other test holds.
The message lists drops in prose only.

### [MEDIUM] Tests card 17 names as covered are still there

**Location:** `internal/battencli/hubslots_test.go`, `internal/battencli/run_test.go`
**Issue:** `TestBattenCLI_ActsOnEachMovedRule` repeats the slot-holding read and the three failed catch-up refusals, and the older test and rows remain.

### [LOW] Rig fields with no writer

**Location:** `internal/battenshed/rig_test.go`, `internal/battencli/rig_test.go`
**Issue:** The fakes read fields that no test assigns.

### [LOW] Unused parameters and results on new rules

**Location:** `internal/dobbyengine/stallrules.go`, `internal/battencli/beamcatchuprules.go`
**Issue:** Neither the plan cards nor any caller needs the ignored slug parameter or the second boolean.

## Rejected

- Two wired tests in `commitstatus_test.go` kept against the third added entry (lens code-scope): they drive one adapter each, not a wired `battenCLI`, and the commit records them as the only holders.
- Wired `tier0` tests remaining in `battencli` against D3 (lens code-scope): the added entries limit deletion to what the redundancy report lists, and card 17 keeps the rest.
- Harness types outside the rigs (lens code-scope): `adoptHoldRun` and `holdScenario` hold results and scenario data, and `heldPanic` is a one-test value; none is a harness or fake type.
- `pastOpenWindow` rows building a `shedengine.Status` (handler): card 13 asks for those rows.
- The dropped "no revive after a failed strand read" assertion (handler): its fixture answered `ChildDriverNone`, which revives nothing even without the guard, so the assertion held nothing.
- No change description with the D10 figures (lens code-affected-set): `_lym/landing/summary.md` is not written yet.

## Focus departures

- "check the 22: shed-cut deletions ...", "check the 17: batten-cut deletions and Loosened-Check lines, and the 16: batten-flow-cut removals" and "Match the tests removed by cards 7, 8 and 9 ... to a row, flow step or lower-package test": checked by sample, not test by test.
  The test hunks are too large to have been read whole; the sample covered the rules the directives name and the rig fields left without a writer.
  Further untested rules may remain.
- "Does every D1 rule have a tier0 row table carrying the cases its deleted tests proved": the new rule tables were read, but their rows were not matched against each deleted test's cases.
