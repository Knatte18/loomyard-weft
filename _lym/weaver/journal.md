## Batch 01-measure-before, attempt 1

Before figures are in _lym/landing/test-cut-figures.md (cards 1 is record-only, no commit).
sheddriver now has 41 top-level tests and 5613 test lines; card 5 must bring it to at most 40 tests and its line budget.
The card gate's test-count budget failed on the planned TestWakeRestarts; the gate's fixer stated it with `lym gate baseline raise` for internal/sheddriver.
Card 4 dropped every wake row from TestGoDriver_Settle. Run is still driven with CompletedWake wired only by
TestGoDriver_WakeRestoresNoLymBound and stopidentity_test.go, and neither checks the row name the closure is asked for;
card 5 should not delete them unless another test keeps the wiring.
Each TestGoDriver_Settle row now also asserts RecordSettlement receives the appended actions.

Reads:
- `internal/sheddriver/rig_test.go`: the package's envelope, status, stop, arbiter and hand-over builders
- `internal/sheddriver/drive_test.go` lines 39-1000: TestGoDriver_Settle, the loop flow table and its deps wiring
- `internal/sheddriver/stopidentity_test.go` lines 1-220: haltRun, haltOutcome, driveHaltRun, seedHaltRecords and checkHandBackStamp
- `internal/sheddriver/driverules_test.go` lines 1-275: TestDecideDrive and TestWakeRestarts rule tables
- `internal/sheddriver/drive.go` lines 749-825: goDriver.facts, including the wake block
