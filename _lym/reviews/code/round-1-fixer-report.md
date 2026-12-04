---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed `Now: e.slotNow()` makes every weighing read the slot clock. The integration test's `slotClock` (farmroute_integration_linux_test.go:220) advances one second per reading, so each weighing would add a second to the waits that test pins (`SlotWaitSeconds() == 1`, ` wait 2.0s `), and the number of weighings depends on real time. A dedicated `choiceClock` field read through `choiceNow()` gives the test a fixed instant with no such effect."
  - id: F9
    disposition: fixed
---

## What changed

Two commits.
The first fixes F1 to F9, the second fixes what the self-check forks found.
F10 is a `decision`-class finding and is left to the parent.

- **F1** `farmchoice.go`: `machineWait` carries `record`, the weighing that picked it, set when `startWait` starts the wait.
  A grant that beats a move is placed with `current.record`, the record of the wait it came from.
- **F2** `gateslot/chooser.go`: `ChoiceRecord` gains `Waiting` and `Priority`, `QueueEntry` gains `Own`, and `Placement.Record` fills them.
  `notePlacement` traces `waiting`, `priority` and `local_unread`.
  `localPickLine` says the wait stayed because the farm was not a tenth ahead when the run already waited here and the farm's finish was lower.
- **F3** `farmroute_integration_linux_test.go`: `TestRunFarmFallsBackAndRerunsLocally` rows carry `wantPlacements`, compared with each written record's `placement`.
  `farmchoice_test.go` gains `TestNotePlacement_LogsTheMachineAndCause`, which captures the Info line through `logger.SetOutput`.
  It is not parallel, since the logger's output and verbosity are process-global.
- **F4** `farmroute.go`: `runFarm` notes a local placement with the rerun cause before `rerunAfterFarm`, keeping the farm attempt's record on `farm`.
- **F5** `farmchoice.go`: `last` is replaced only by a weighing that names a farm.
  `placed` takes `farmUp` and gives a local grant the cause "the farm is no longer up" when the farm is down or the kept weighing picked the farm.
  `placeRun` prints that cause through the new `stayLine`, and `localPickLine` drops its now unreachable farm-less branch.
  `gatecli/doc.go` is reworded.
- **F6** `ChoiceRecord.LocalUnread` is set by `weighMachines` when the pool is unreadable.
- **F7** `chooser_test.go`: `TestChooseMachine` has literal `wantLocalRT`, `wantLocalWait` and `wantFarmWait` columns and compares the whole `Choice`.
  A new `TestPlacementRecord_KeepsTheInputsThatDecideThePick` pins the F2 fields.
- **F8** `run.go`: new `choiceClock` field and `choiceNow()`, used by `weighMachines`.
  `TestPlaceRun_ARunKeptOnThisMachineSaysWhy` fixes the weighing instant and compares the farm wait as exactly 600 s, without `math.Round`.
- **F9** The barred-run row and its `wantCause` and `wantWeighed` columns are gone from `TestPlaceRun_ARunKeptOnThisMachineSaysWhy`, which is now a single scenario.
  The bar cause is asserted by the placement column of `TestRunFarmFallsBackAndRerunsLocally`.
  A new `TestPlaced_ALocalGrantWithTheFarmGoneSaysTheFarmWentDown` covers the cause `placed` gives.
- Self-check: the unread-pool record keeps the run's priority, and the comments that called the record the run's "last weighing" now name the weighing that placed the run.

## Red-checks

Each break was made in the working tree after the commit, run through `lym gate test`, and restored with `git diff` empty afterwards.

- `TestChooseMachine`: swapping `LocalRunTime` and `LocalWait` in `ChooseMachine` failed 24 of its rows, those whose run time or wait is not zero.
- `TestPlacementRecord_KeepsTheInputsThatDecideThePick`: removing the `Own` assignment failed all three rows.
  The `Waiting` and `Priority` assertions were not broken on their own.
- `TestPlaceRun_ARunKeptOnThisMachineSaysWhy`: `Now: time.Now()` in `weighMachines` failed it, since the holder's 2023 start then leaves a farm wait of 0.
- `TestPlaced_…`: removing the cause failed the farm-picked row, and dropping `!farmUp` failed the farm-down row.
- `TestNotePlacement_LogsTheMachineAndCause`: replacing `logger.Info` with `_ = fields` failed it.
- `TestRunFarmFallsBackAndRerunsLocally` (tier 1): replacing the rerun's `notePlacement` with `_ = cause` failed the three rerun rows and the parent.
  Replacing `record.Placement = e.placement` in `run.go` failed all ten.
- Not red-checked: the `current.record` path of F1, which no test drives, since a local grant that beats a move needs a race the scripted leaser cannot set up deterministically.

## Self-check

- fix-code-correctness, LOW: a local grant with a local pick and the farm down printed the farm figures — fixed, `placed` takes `farmUp`.
- fix-proposal, MEDIUM: the same case, which the doc sentence contradicted — fixed with the one above.
- fix-code-correctness, LOW: the unread-pool record left `Priority` at 0 — fixed.
- fix-consistency, LOW: comments still called the record the run's last weighing — fixed.
- fix-consistency, LOW: the `placeTier` and package doc lines on redialing did not name the new rules — fixed.
- fix-consistency, LOW: `Placement.Record`'s doc was silent on the new fields — fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.
`F10` is a `decision`-class finding, so it went to the parent and is not in this report's dispositions.

## Rulings

None.
