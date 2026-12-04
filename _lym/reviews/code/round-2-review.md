---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: placeTier passes current.record, the weighing that picked the wait being left, to placed on a grant that beats a move (farmchoice.go:117-119), and placed gives a local grant whose kept weighing picked the farm the cause that the farm is no longer up (farmchoice.go:325-327), which placeRun prints through stayLine.
  - id: F2
    status: resolved
    answer: ChoiceRecord now carries Waiting and Priority, QueueEntry carries Own, notePlacement logs waiting and priority, and localPickLine names the tenth margin when the wait stayed here.
  - id: F3
    status: resolved
    answer: TestRunFarmFallsBackAndRerunsLocally compares each written record's placement machine and cause, the farm attempt and its local rerun included, and TestNotePlacement_LogsTheMachineAndCause checks the Info line's message, machine and cause.
  - id: F4
    status: resolved
    answer: runFarm notes a local placement with the rerun cause after the farm attempt's record is written (farmroute.go:341-342).
  - id: F5
    status: resolved
    answer: last is replaced only by a weighing that names a farm (farmchoice.go:111-114), placed takes farmUp and gives the farm-down cause, and doc.go:517-518 covers a farm lost during the wait.
  - id: F6
    status: resolved
    answer: The unread-pool record sets LocalUnread and the priority (farmchoice.go:199-200), and notePlacement logs local_unread.
  - id: F7
    status: resolved
    answer: TestChooseMachine pins LocalRunTime, LocalWait, FarmRunTime and FarmWait as literal columns and compares the whole Choice exactly; the sum check is gone.
  - id: F8
    status: resolved
    answer: Fixed differently through a choiceClock read by choiceNow; the test fixes the weighing instant and the holder's Since to the same weighedAt, so the 10m0s figure no longer depends on the wall clock. The reason given, that slotClock advances per reading in the integration test, holds.
  - id: F9
    status: resolved
    answer: The barred-run row is gone from TestPlaceRun_ARunKeptOnThisMachineSaysWhy, and the integration table's barred rows assert the placement.
  - id: F10
    status: open
findings:
  - id: F11
    severity: BLOCKING
    class: design
    location: internal/gatecli/doc.go:516
    summary: internal/gatecli/doc.go grows from 1035 to 1038 lines against its unchanged ratchet entry of 1035 (cmd/lym/filelength_test.go), which PATTERN-file-length forbids; the guard test runs only at parent-align and finalize, so no gate of this round caught it.
    fix: "Bring internal/gatecli/doc.go from 1038 lines to 1035 or fewer. Replace the four lines doc.go:516-519 (from `A run the machine choice keeps here prints...` through `A grant that beats a move keeps the weighing that picked the wait it came from.`) with one line: `// A run kept here prints the figures the machine choice compared, or that the farm went down while it waited.` That cuts 3 lines. The grant-beats-a-move rule stays documented on placeTier (farmchoice.go:76), and doc.go:520 already says each placement is recorded. If the count lands under 1035, lower the `internal/gatecli/doc.go` entry in cmd/lym/filelength_test.go to the new count."
  - id: F12
    severity: BLOCKING
    class: design
    location: internal/gateslot/runlog.go:161
    summary: internal/gateslot/runlog.go holds 1039 lines while the diff sets its ratchet entry to 1038 (cmd/lym/filelength_test.go:45), so PATTERN-file-length's guard fails; the entry was set at commit ffe8e19 and the comment fix commit c9f772a added a line after it.
    fix: "Cut runlog.go to 1038 lines: delete the line `// It is also nil on a record written before the field existed.` from the Placement field's comment (runlog.go:161, inside RunRecord), so the comment reads that Placement is nil on a record of a run that was never placed, such as a carried tier. The ratchet entry of 1038 then matches. The other way, raising the entry to 1039, also satisfies the guard, since 1039 is still below the base's 1089."
  - id: F13
    carries: F10
    severity: LOW
    class: scope
    location: internal/gatecli/test_integration_test.go:2086
    summary: The tier-timeout unit raised from 500ms to 3s in TestGateTest_TimeoutsOrphansAndSignalsLeaveNoProcessOrSlot is still not named in _lym/landing/summary.md, which the parent ruled in scope; the summary's Tests section also still describes the barred-run row that round 1's F9 fix removed.
    fix: "Leave the test as it is; it still kills a stand-in held past the timeout and checks the timeout line. In _lym/landing/summary.md under `## Design decisions`, add a bullet saying TestGateTest_TimeoutsOrphansAndSignalsLeaveNoProcessOrSlot's tier-timeout unit goes from 500ms to 3s, because the 500ms timeout killed the stand-in before it recorded itself in a 175 s tier1 run at -p=4 -parallel=12, as the commit's Loosened-Check trailer measures. In `## Tests`, replace the sentence `A second row checks that a farm: false tier records its bar and prints nothing under auto.` with one saying TestRunFarmFallsBackAndRerunsLocally checks each written record's placement, a barred tier under auto included, and that TestNotePlacement_LogsTheMachineAndCause checks the trace line."
---

### [BLOCKING] gatecli doc.go grows past its ratchet entry

**Location:** `internal/gatecli/doc.go:516`
**Issue:** The base holds 1035 lines and the ratchet entry is 1035.
The round-1 fixes (5b2214f, 2a73fd3) grew the farm-placement paragraph to 1038 lines, and the entry was not touched.
`TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` carries `//lym:only parent-align finalize`, so the tier runs of this round never ran it; it will fail at Finalize.
The change description's claim that the paragraph rewrite "keeps the ratcheted `doc.go` at its length" no longer holds.

### [BLOCKING] gateslot runlog.go is one line over the ratchet entry the diff sets

**Location:** `internal/gateslot/runlog.go:161`
**Issue:** The diff lowers the `runlog.go` entry to 1038, which matched the file at ffe8e19.
At c9f772a the file became 1039 lines and stayed there, so the guard reports `1039 lines, past its ratchet entry of 1038`.

### [LOW] The timeout-unit change is still unaccounted for in the change description

**Location:** `internal/gatecli/test_integration_test.go:2086`
**Issue:** The parent ruled round 1's F10 in scope as fixer work, and the fixer left no disposition.
The test's assertions are unchanged: the stand-in still holds past the tier timeout, and the test still checks exit code 1, the timeout line and the killed grandchild, so it checks what its name says.
The commit carries a `Loosened-Check:` trailer with a measured cause.
What remains is the summary: it names neither the change nor its cause, and its Tests section describes a row the F9 fix dropped.

## Rejected

- The record keeps no timestamp of the weighing (`Placement.Now`), and `QueueEntry` keeps no slot number for a holder above a lowered count.
  So the finishes and the pick are recoverable from the record, but the waits cannot be recomputed from the queues it keeps.
  This is not a BLOCKING gap, and this incremental round raises no new finding below BLOCKING.
- A local wait that was picked on its figures, with the farm down when the grant arrives, prints "the farm is no longer up" in place of the figures; the record still keeps the weighing.
  The cause is true when it is printed, and this is not BLOCKING, so it is not raised.
- A weighing figure dropped from the Info line fails no test; the line's message, machine and cause are pinned, and the trace is no record another module reads.
