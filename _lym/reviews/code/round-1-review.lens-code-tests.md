```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or fixes, I name the test that would catch its break.

**Critical behaviours and the tests that pin them**

1. A local pick from `placeTier` prints a stderr line with its figures. This is the defect the change fixes. Pinned by `TestPlaceRun_ARunKeptOnThisMachineSaysWhy`, row `AWeighingThatPicksThisMachinePrintsAndRecordsItsFigures`, which checks the exact line (`internal/gatecli/farmchoice_test.go:209-212`).
2. A local pick logs `gate test: tier run placed` at Info with the cause or the figures. This is the logging half of the red-first criterion. Pinned by none: the test reads `e.placement` and stderr, never the trace.
3. The placement reaches the written run record, through `writeRecord` setting `record.Placement = e.placement` (`internal/gatecli/run.go:811`). This is what lets a later read recover the pick. Pinned by none: no test decodes `placement` from a written record.
4. The placement on the farm path and on a farm fallback: the farm attempt's own record (`farmroute.go:335`) carries machine farm, and the local rerun or fallback carries machine local with the fallback cause (`farmroute.go:194`). Pinned by none. `TestRunFarmFallsBackAndRerunsLocally` (`farmroute_integration_linux_test.go:80-150`) reads `wantRecords` outcomes but no placement.
5. The `runGreenAware` → `placeRun` extraction keeps slot hold and release, single start reporting, halt and fallback reruns. Pinned by `TestRunFarmFallsBackAndRerunsLocally`: `requireHeldSlot`, the lease-released check, `wantLocal` and `wantRecords` (`farmroute_integration_linux_test.go:167-187`).
6. A barred run under auto stays silent. Already pinned by `TestRunFarmFallsBackAndRerunsLocally`, row "a tier kept off the farm under an auto host stays silent" (`farmroute_integration_linux_test.go:121-124`).
7. `Choice` carries the right run times and waits in the right fields. These feed the record and the line. Pinned in part: `TestPlaceRun` pins the farm wait at 600 s and zero for the local wait and both run times. `TestChooseMachine` checks only the sum identity (see F4).
8. The loosened tier-timeout test (`test_integration_test.go:2086`) still checks what its name states. The stand-in under `helperHoldEnv` "sleeps until killed" (`test_integration_test.go:58`), so a 3 s timeout still kills it and the timeout line is still asserted. No finding.

**Findings**

- **F1 — MEDIUM, design**
  - Location: `internal/gatecli/farmchoice_test.go:196` (`TestPlaceRun_ARunKeptOnThisMachineSaysWhy`).
  - Summary: the red-first criterion says a local keep "must print and log why", but no test checks the trace line. Dropping the `logger.Info` call in `notePlacement` (`internal/gatecli/farmroute.go:222`) passes every test. That silent stay-local is the defect this task fixes.
  - Evidence: `farmchoice_test.go:243-262` asserts only stderr, `done`/`held` and `e.placement`.
- **F2 — MEDIUM, design**
  - Location: `internal/gatecli/farmroute_integration_linux_test.go:80` (`TestRunFarmFallsBackAndRerunsLocally`).
  - Summary: no test checks that a written run record carries `placement`. Dropping `record.Placement = e.placement` (`run.go:811`), the `runGreenAware` defer clearing it (`run.go:618`), or the fallback's machine and cause (`farmroute.go:194`) passes every test, which loses the record the decision asks for.
  - Fix: assert each written record's `placement` in the broad table that already reads the records. Expect machine local with the bar cause on the bar rows and the fallback cause on the no-farm row. Expect machine farm on the farm attempt's record and machine local with the rerun cause on the rerun's.
  - Evidence: `farmroute_integration_linux_test.go:96-97` (`wantRecords` checks outcomes only) and `farmchoice_test.go:249` (reads `e.placement`, not a record).
- **F3 — LOW, consistency**
  - Location: `internal/gatecli/farmchoice_test.go:214-217`, the row `ABarredRunRecordsItsCauseAndPrintsNothingUnderAuto`.
  - Summary: this is a narrow row. Its "prints nothing under auto" half duplicates the row "a tier kept off the farm under an auto host stays silent" (`farmroute_integration_linux_test.go:121-124`). Its record half belongs as a placement assertion in that broad table (see F2), so the row can go.
- **F4 — LOW, design**
  - Location: `internal/gateslot/chooser_test.go:262-268` (`TestChooseMachine`).
  - Summary: the new assertion is tautological. It checks `LocalWait+LocalRunTime == LocalFinish` and the farm equivalent, which is the formula `ChooseMachine` uses itself (`chooser.go:206`). It then zeroes the new fields before the exact compare. A swap of `LocalWait` and `LocalRunTime`, or of either run time, passes.
  - Fix: add `wantLocalWait`, `wantLocalRun` and `wantFarmWait` literals to the table and compare the whole `Choice` exactly.
  - Evidence: `chooser_test.go:262-268` (the diff's lines 191-196) and `chooser.go:204-208`.
- **F5 — LOW, design**
  - Location: `internal/gatecli/farmchoice_test.go:224`.
  - Summary: the expected line depends on the wall clock. The farm holder's `Since` is `time.Now()`, and `weighMachines` stamps `Placement.Now` with its own `time.Now()` (`farmchoice.go:197`). "10m0s" therefore holds only when less than 0.5 s passes between them. The 600 s rounding hides this except under heavy load.
  - Fix: set `Since` far enough in the future, or round the expected value on a margin the test controls. Do not rely on the gap staying under half a second.

Tool calls:
1. Grepped `helperHoldEnv`/`helperUnitEnv` uses and placement/fallback/stays-local assertions in the `gatecli` tests, to find which existing tests cover the changed paths. The manifest held no test files beyond the diff.
2. Read `internal/gatecli/farmroute_integration_linux_test.go:60-189`, the broad farm-route table test, to see what it asserts about records and silence. The manifest lacked it.

I created no throwaway repositories.
