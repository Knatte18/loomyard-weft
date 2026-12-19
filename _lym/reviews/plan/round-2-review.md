---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
    answer: "Settled by the added entry titled \"A wired tier0 test that alone holds a rule moves into the flow or a row\", which card 17 step 3 follows."
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
findings:
  - id: F19
    severity: BLOCKING
    class: design
    location: "_lym/plan/14-batten-tier0-rig-wiring.md#TestBattenCLI_ActsOnEachMovedRule"
    summary: "Cards 13, 14 and 17 account for a deleted test by naming the rule function or case that takes it over, not row by row, so rows nothing else holds are lost: the window-closed and goto-back rows of the reopen test (they rest on windowClosed and pastOpenWindow, which windowReopens only receives as booleans) and the asking dobby's own run in the hub-slot test"
    fix: "(1) Card 13: add under **Create:** `plan:internal/battencli#closesWindowAt` -> `func closesWindowAt(producer string) bool`, the row switch of battenCLI.windowClosed (window.go:133-139: Close-Window, Land and Worktree-Teardown), in armrules.go; add `internal/battencli#battenCLI.windowClosed` under **Edit:**, which calls it and reads close_window only when it answers true; add a **Uses:** block with `internal/battencli#pastOpenWindow`. TestArmRules gains rows: closesWindowAt true for Close-Window, Land and Worktree-Teardown and false for Run-Shed; pastOpenWindow false for a status still at Open-Window with an Open-Window history entry, and true for one back at Run-Shed whose history holds Open-Window and Close-Window. Card 14's deletion bullet for TestBattenPreRun_ReopensTheWindowWithNoClientAttached then names the windowReopens, closesWindowAt and pastOpenWindow rows. Checked with validate-plan --overlay: these target changes add no blocking finding. (2) Card 14: reword the HubSlots case to read one hub twice, with the run parented on the prime: as the dobby of another beam it counts (OtherRuns 1), and as the prime's own dobby it is left out (OtherRuns 0), which is the TheAskingDobbysOwnRunIsLeftOut row (hubslots_test.go:77) and the `driver != geom.Slug` filter of HubSlots that no countsInHubSlots row holds. Unverified: that each moved assertion still fails once the code it covers is broken."
  - id: F20
    severity: BLOCKING
    class: scope
    location: "_lym/plan/17-batten-cut.md:90"
    summary: "The decision record's D2 criterion (no battencli test file but the flow rig, rig_test.go and testmain_integration_test.go declares a harness or fake type) is carried by no card: step 3 moves only the fakes of the moved cases yet claims the criterion follows, while types such as fakeOwners, which kept tier1 flows use, stay in other files"
    fix: "In card 17 step 3, after the deletions, move every harness, fake and recorder type a surviving test declares elsewhere, with its methods and constructors: into rig_test.go when a tier0 test uses it (the test files carry no build tag, so the tier1 flows reach it there too), else into flowrig_integration_test.go. Say that afterwards no other _test.go file of the package but testmain_integration_test.go declares one. Examples that kept flows use today: fakeOwners (owner_helper_test.go:13), catchUpPushFixture (catchupflow_integration_test.go:56), accountResolutionRecorder and madeRecorder (createflow_integration_test.go:828, :867) and failedStopRecorder (readoptflow_integration_test.go:29). Drop the clause that says the criterion follows from moving the sole-holder cases' fakes. All these files are already in the card's list, so no target changes."
---

### [BLOCKING] Deleted tests are accounted for by function, not row by row

**Location:** `_lym/plan/14-batten-tier0-rig-wiring.md`, with cards 13 and 17.

**Issue:**

- Card 14 says the rule rows of `TestBattenPreRun_ReopensTheWindowWithNoClientAttached` are `windowReopens` rows.
  `windowReopens` takes `past` and `closed` already computed, so no row of it can hold `StillAtOpenWindow`, `AtCloseWindowOpensNone`, `PastCloseWindowOpensNone` or `GotoBackToRunShedOpensAgain` (`reopen_window_test.go:136-140`).
  The deciding code is `battenCLI.windowClosed`'s row switch and `pastOpenWindow`'s history read.
  A grep of the package's tests finds no other test of either, and card 14's window cases name none of these states.
  The record's goal is that no rule is left untested.
- Card 17 says the wiring test's `HubSlots` case covers `TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone`.
  Card 14 prescribes one run that holds a slot and one that holds none.
  The test also leaves out the asking dobby's own run, which holds a slot and is dropped by `HubSlots`' driver filter (`dobbyreads.go:130`).
  The only other `HubSlots` test, `dobbyFlowHubSlotRows`, always reads as `a-beam` over runs the prime drives, so it never reaches that exclusion.

Round 1's F7 and F8 were the same kind of gap in card 14.

### [BLOCKING] battencli's one-rig criterion has no card

**Location:** `_lym/plan/17-batten-cut.md`, step 3.

**Issue:** The record's acceptance criterion for D2 bars harness and fake types outside battencli's two rigs and its TestMain file.
Card 14 moves the receiver fake's helpers, card 15 moves functions only, and card 17 step 3 moves only the fake a relocated case needs.
`fakeOwners`, the recorders of the createflow and readoptflow files and `catchUpPushFixture` therefore stay where they are.
Cards 10 and 22 have this consolidation step for their packages.

## Focus verdicts

- Extracted rule functions: each signature can be met with reads, seam calls, writes and error returns where they are today, apart from the window rows in F19.
- Card 16: the narrowings of the dobby, teardown and createflow steps keep their checks; see the first bullet under Rejected for beamflow.
- Cards 8 and 14: the named harness and seams can drive the prescribed steps.
  `passHarness.tick` runs the whole `daemon.tick`, the catch-up included.
- Card 20: `waitChild`, `holdScenario` and `holdStep` are not in its move list.
  Card 22 step 3 folds every remaining harness type into `rig_test.go`, so this is no finding.
- Cards 9 and 14 against the removed tests: card 9's steps hold its subtests; card 14's gaps are F19.
- Comment and `pattern/` citations: cards 9, 10, 14, 16, 17 and 22 each prescribe the search.

## Rejected

These were seen and are not raised: an incremental round raises a new finding only at BLOCKING on a changed hunk.

- Card 16 removes `BeamHeldByItsLandingNamesTheLandingAndItsParent`, which seeds the board entry `b` with `seedBoardTask`.
  The next subtest, `BeamAtBeamAwaitIsAdmittedAndFromFinalizeItsLandingHoldsIt`, opens with `board.SetStatus("b", nil)`, which returns `ErrTaskNotFound` for an entry the board lacks (`store.go:620-624`).
  It would need that seeding moved into it.
  Unverified: whether `hubforge.AddPairWith` writes a board entry for `b`, which would make the removal safe.
  The hunk is unchanged.
- Card 2 gives `overrunFallback` when "the row is held", but `daemon.overrunBound` falls back when no phase holds the row (`runstall.go:281-284`).
  The hunk is unchanged, and the card's "Behaviour does not change" binds the code.
- Card 14's account of `TestBattenPreStep_RefusalKinds` drops its check that no refusal is marked transient (`step_test.go:172`).
  The hunk is changed, but this is below BLOCKING.

## Focus departures

- "Card 16: read whole beamflow_integration_test.go, catchupflow_integration_test.go, teardownflow_integration_test.go, dobbyflow_integration_test.go and createflow_integration_test.go."
  `catchupflow_integration_test.go` was read from line 370 to the end, which holds the one test card 16 edits; the other four were read whole.
- "Cards 8, 14 and 21: trace each prescribed flow or wiring step seam by seam."
  Card 21 was not traced: its file is unchanged, so no finding against it could be raised this round.
