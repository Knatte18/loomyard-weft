---
round: 2
exclude_lenses: []
focus:
  - "D2 and its review criterion in decision-record.md: does the design keep every read, seam call and write on the branch and in the order the existing code has? Check `settleUndecided` (`LiveRed` on the auto-accept branch), `softCapRule` (previous round's decision and ledger reads), `settleUnconverged` with `retireContinue` then `escalateRecording`, and `escalateRecording` calling `OnHalt` before its `state()` read, all in `internal/shedadapters/bouncer.go`, and the other rule families D2 moves."
  - "D2, D5, D6 and their acceptance criteria: do the rows and tests asked for match the test-economy rule, and do the decisions agree on which cases of a moved rule are kept or deleted?"
  - "D2's `sheddriver` bullet and D4's flow: where is each thing `TestGoDriver_Settle` in `internal/sheddriver/drive_test.go` asserts (seam order, appended settle records, what a hand-back leaves on disk, a nil optional `Deps` group per `PATTERN-shed-driver`) tested after the cut, given what `decideDrive` in `driverules.go` actually returns?"
  - "D2's `loomshed` bullet and D4's red-first table: is it settled which red-first cases are tested at `tier0` and which at `tier1`, including the cases in `internal/loomshed/redfirstgate_test.go` that need real git?"
  - "D6 and D7: are the before and after cost figures obtainable from `lym gate report` when they are needed, for every package the cut touches, including one left with no `tier1` test, and is each tool behaviour they rest on stated with its pin?"
---
