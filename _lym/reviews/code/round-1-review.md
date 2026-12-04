---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go:113
    summary: A local grant that arrives while the wait moves to the farm keeps the weighing that picked the farm, so the record shows a farm pick with no cause and the stderr line gives a reason that did not decide the placement.
    fix: "Give machineWait a field `record *gateslot.ChoiceRecord`, set at farmchoice.go:118 to `last` when startWait starts the wait. At farmchoice.go:114 pass `current.record` to `placed` instead of `last`, since the grant belongs to the wait being left. In placeRun's local-grant branch (farmroute.go:195-198), print localPickLine only when `placed.choice.Machine` is local. When the kept weighing picked the farm, set `record.Cause` to a line saying the local grant arrived as the wait moved to the farm, and print that cause line as the cause path at farmroute.go:202 does."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gateslot/chooser.go#Placement.Record
    summary: The record lacks chooser inputs that decide the pick, so a later read cannot recover it as the amended entry asks. Missing are the machine the run already waited on (the move margin), the run's own priority (which local waiters and farm requests count) and which local ticket is the run's own (PID).
    fix: "In ChoiceRecord add `Waiting string json:\"waiting,omitempty\"`, filled in Placement.Record from `p.Waiting.String()` when p.Waiting is not MachineNone, and `Priority int json:\"priority\"` from `p.Priority`. In QueueEntry add `Own bool json:\"own,omitempty\"`, set for a waiter whose PID equals p.PID (gateslot.Waiter carries PID, read in localWait). Add `waiting` to notePlacement's trace fields (farmroute.go:212). In localPickLine, when Waiting is local and the farm finish is below the local one, say the wait stayed because the farm was not a tenth ahead."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmroute_integration_linux_test.go#TestRunFarmFallsBackAndRerunsLocally
    summary: "The red-first criterion says a local keep must print and log why, but no test checks the Info trace line or a written record's placement. Dropping logger.Info in notePlacement, `record.Placement = e.placement` in writeRecord (run.go:811) or the fallback's cause (farmroute.go:194) passes every test."
    fix: "In TestRunFarmFallsBackAndRerunsLocally's table, add the expected placement (machine and cause) to each wantRecords entry and compare it with the decoded record's `placement`. Expect local with the bar cause on the bar rows, local with the fallback cause on the no-farm row, farm on a farm attempt's record and local on its rerun. Assert the `gate test: tier run placed` line with its machine and cause in the same test, or in TestPlaceRun_ARunKeptOnThisMachineSaysWhy for the local pick. Unverified: whether internal/logger offers a test capture of Info lines; if it does not, read the trace file the call writes. Unverified: that each new assertion fails once the code it covers is broken."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:337
    summary: "A farm attempt rerun once on this machine writes the rerun's record with placement machine farm, though PlacementRecord.Machine is documented as the machine the run took its slots on (chooser.go:109)."
    fix: "In runFarm, before the rerunAfterFarm call at farmroute.go:337, call `e.notePlacement(run, gateslot.PlacementRecord{Machine: gateslot.MachineLocal.String(), Cause: cause, Choice: e.placement.Choice})`, so the farm attempt's record written at :335 keeps farm and the rerun's record says local with the rerun cause."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go:109
    summary: "When the farm goes down while a run waits here, the next weighing has no farm and replaces `last`, so the record loses the figures that placed the run. The line then prints no figures, which contradicts doc.go:516."
    fix: "At farmchoice.go:108-110, replace `last` only when the new record names a farm (`record.FarmHost != \"\"`) or `last` is nil, so the kept weighing is the last one with both machines. In placeRun's local-grant branch, when the grant came with the farm down, set record.Cause to \"the farm is no longer up\" and print it through the cause path. Reword doc.go:516 so it also covers a farm that went down during the wait. Unverified: placeTier passes no farmUp to placed today, so the fix must carry it on the placement."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go:194
    summary: An unreadable local pool before the wait records a farm pick with zero finishes and nothing that says the pool was unread, so a later read sees a pick on 0 s against 0 s.
    fix: "Add `LocalUnread string json:\"local_unread,omitempty\"` to gateslot.ChoiceRecord, and set it to err.Error() in the ChoiceRecord that weighMachines returns at farmchoice.go:194. Add it to notePlacement's trace fields."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gateslot/chooser_test.go:262
    summary: "TestChooseMachine's new assertion is tautological: it checks each finish equals wait plus run time, the formula ChooseMachine uses, then zeroes the new fields. A swap of LocalWait and LocalRunTime passes."
    fix: "Add `wantLocalWait`, `wantLocalRun` and `wantFarmWait` literal columns to the table, worked out from each row's records and queues. Build `want` with all of them and compare the whole Choice exactly. Drop the sum check and the zeroing. Unverified: that the exact compare fails once a field is swapped."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmchoice.go:197
    summary: "TestPlaceRun_ARunKeptOnThisMachineSaysWhy depends on the wall clock: the farm holder's Since is time.Now() in the test, and weighMachines stamps Placement.Now with its own time.Now(). So the exact 10m0s line and the rounded 600 s hold only while under half a second passes between them."
    fix: "In weighMachines, set `Now: e.slotNow()` instead of `time.Now()`, and update the slotClock field comment (run.go:533) to say it also stamps the weighing. In the test, set `slotClock` to return a fixed instant and use it for the holder's Since. Then the farm wait is exactly 600 s, and math.Round can go."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/farmchoice_test.go:214
    summary: "The row ABarredRunRecordsItsCauseAndPrintsNothingUnderAuto is narrow. Its silence half duplicates the row \"a tier kept off the farm under an auto host stays silent\" of TestRunFarmFallsBackAndRerunsLocally, and its record half belongs in that table's placement assertion (F3)."
    fix: Once F3 adds the placement assertion to TestRunFarmFallsBackAndRerunsLocally's barred rows, drop this row from TestPlaceRun_ARunKeptOnThisMachineSaysWhy, along with the wantCause and wantWeighed columns that only it uses.
  - id: F10
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/test_integration_test.go:2086
    summary: The tier-timeout unit raised from 500ms to 3s in TestGateTest_TimeoutsOrphansAndSignalsLeaveNoProcessOrSlot traces to no decision in the amended entry, and no placement change forces it. The change description does not mention it.
    fix: "Two choices. Accept it as a gate-stability edit and name it in _lym/landing/summary.md's Design decisions with the measured cause from its Loosened-Check trailer. Or revert test_integration_test.go:2077 and :2085-2086 to the 500ms unit and file the flake as its own task."
---

### [MEDIUM] A grant that beats a move keeps the weighing that picked the farm

**Location:** `internal/gatecli/farmchoice.go:113`
**Issue:** The run moves its wait to the farm, and `endWait` finds that the local wait was already granted. `placed(left, view, last)` keeps `last`, which is the weighing that picked the farm.
`placeRun` then records `Machine: local` with an empty cause and a choice whose `Machine` is `farm`.
It also prints `localPickLine`, which says the machine choice keeps the run here, quoting a farm finish below the local one.
The printed reason is false: a grant beating the move kept the run here, and the record says the weighing alone decided.

### [MEDIUM] The run record cannot recover a pick the move margin or a priority decided

**Location:** `internal/gateslot/chooser.go#Placement.Record`
**Issue:** `ChooseMachine` reads `p.Waiting` through `pickMachine`, so a run already waiting here stays unless the farm is a tenth ahead.
It reads `p.Priority` and `p.PID` in `localWait`, and `p.Priority` in `farmWait`, to decide which waiters and queued requests count ahead of the run.
`ChoiceRecord` keeps none of these, and `RunRecord` holds no priority field.
A record of a local pick whose farm finish is lower, kept by the margin, reads as an unexplained pick.
A local wait counted from a subset of the recorded waiters cannot be recomputed.
The amended entry asks for the chooser's inputs "so a later read can recover the pick".

### [MEDIUM] Neither the trace line nor the written record is pinned by a test

**Location:** `internal/gatecli/farmroute_integration_linux_test.go#TestRunFarmFallsBackAndRerunsLocally`
**Issue:** `TestPlaceRun_ARunKeptOnThisMachineSaysWhy` reads stderr and the in-memory `e.placement`, never the `gate test: tier run placed` Info line or a run record on disk.
The decision record's red-first criterion asks that a local keep "print and log why", and the record field is the amended entry's main deliverable.
Removing either the log call or the `writeRecord` assignment leaves every test green.

### [LOW] A farm attempt's local rerun records machine farm

**Location:** `internal/gatecli/farmroute.go:337`
**Issue:** `placeRun` notes `farm` before `runFarm`.
A farm attempt with no verdict, a shortage, a runner crash, slice pressure or a tool skip is rerun through `rerunAfterFarm`, which takes local slots.
Its record is written through `report` and `writeRecord` with `e.placement` still `farm`.

### [LOW] A farm that goes down mid-wait erases the weighing that placed the run

**Location:** `internal/gatecli/farmchoice.go:109`
**Issue:** With `farmUp` false, `weighMachines` builds a placement with no farm, and `ChooseMachine` returns a local choice with zero figures.
That replaces `last`, so the record and the line lose the figures that started the wait.
`internal/gatecli/doc.go:516` says a run the machine choice keeps here prints the figures it compared, which this path does not.

### [LOW] An unreadable local pool leaves an unexplained zero weighing

**Location:** `internal/gatecli/farmchoice.go:194`
**Issue:** The record is `{Machine: farm, FarmHost}` with every figure zero.
Only a Warn trace line says the pool was unread.
If that farm request then fails, the local placement keeps this record beside the farm's cause.

### [LOW] TestChooseMachine's new assertion checks the formula against itself

**Location:** `internal/gateslot/chooser_test.go:262`
**Issue:** The sum check repeats `chooser.go:206`, and the new fields are zeroed before the exact compare.
No literal pins `LocalRunTime`, `LocalWait` or `FarmWait`, which the record and the stderr line print.

### [LOW] The local-pick test depends on the wall clock

**Location:** `internal/gatecli/farmchoice.go:197`
**Issue:** The expected farm wait is 600 s minus the time between the test's `time.Now()` and the weighing's.
The exact "10m0s" line fails once that gap passes half a second on a loaded machine.

### [LOW] A narrow test row duplicates the broad farm-route table

**Location:** `internal/gatecli/farmchoice_test.go:214`
**Issue:** The barred-under-auto silence is already a row of `TestRunFarmFallsBackAndRerunsLocally`.
The row's one new check, the recorded bar cause, belongs in that table with the placement assertion F3 adds.

### [LOW] An unrelated tier-timeout change rides in the range

**Location:** `internal/gatecli/test_integration_test.go:2086`
**Issue:** Commit `72e1b0aca` lengthens the kill-path test's unit for a load-induced miss.
Its `Loosened-Check:` trailer gives a measured cause, and the test still asserts the timeout kill and line, so the loosening holds.
No decision asks for the change and the change description does not name it, so keeping it is the parent's call.

## Rejected

- The trace and the stderr line skip a cancelled call and a refused local acquire (`placed.code != 0`). Neither is a placement, and the old code printed nothing there either.
- The build step's record carries the placement of the tier it precedes. The build ran in that tier's slots, so the placement is accurate.
- The dropped `gatecli` package doc sentence ("with no farm up … exactly as with no farm"): the behaviour is unchanged and still stated at `farmchoice.go:70`, so no reader loses it.
- The `Root-Cause:` trailer names the silent local grant, which the diff removes. The parent's amendment replaced the farm-bar fix with this observability scope, so the trailer names the defect the amended entry asks to fix.
- The change description's 3–7 ms and 650–1540 ms figures are read from existing run records about the old behaviour, not offered as evidence about the changed code, so the measurement bullets do not apply.
- The Merge danger call of `one-way` with blast radius `gate` matches the diff: the new run record field is additive, and readers tolerate unknown keys per PATTERN-tolerant-records.
