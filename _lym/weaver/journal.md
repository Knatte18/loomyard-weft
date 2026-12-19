## Batch 01-cmd-wiring-table, attempt 1

cmd/lym after card 1: 11665 test lines and 97 top-level tests, against 11782 and 112 before.
Change description, cmd/lym list: each folded test's rule is now a row of TestRootWiring under the check of its area;
the other redundancy candidates, TestCLITree_EveryCommand (cited by PATTERN-cli-cobra, D6) and
TestCLIForm_EveryCommand (//lym:only marker, D6), are kept.
The redundancy report is in .scratch/test-redundancy-test-cut-cli-misc.md.

Reads:
- `cmd/lym/main_test.go` lines 40-72: TestRootWiring and its row table

## Batch 02-drift-rig, attempt 1

driftengine's before-cut redundancy report was taken before any test of the package changed;
it is the internal/driftengine section of .scratch/test-redundancy-test-cut-cli-misc.md (stderr: "redundancy: internal/driftengine (48 tests)").
The rig is commitstore_test.go (tier0: store, per-verb fixtures, tree writers, readers, config seeders) and capturerig_test.go (!windows, spawning tests).
Card 2 did not list gateLoopSeats, fakeChair and newAskingJudge, so they stay in verify_test.go and the rig calls gateLoopSeats from there;
the constants and vars the fixtures use (keyValuePattern, verifyBaseline, darnRows, testRunDirRel and the like) also stay in their test files.
A cut that empties one of those test files has to move what the rig still uses.
`lym loom lint-comments` refuses a header line of 120 characters or more.

Reads:
- `internal/driftengine/commitstore_test.go` lines 139-545: requireOneRecordsCommit and the baseline, recapture, check and expect fixtures with their methods
- `internal/driftengine/commitstore_test.go` lines 542-900: verifyFixture, newVerifyFixture and its methods
- `internal/driftengine/commitstore_test.go` lines 900-1240: judgeFixture, spawnFixture, tree writers and readers, config seeders
- `internal/driftengine/capturerig_test.go`: captureFixture, newCompareFixture, eventually, readFile, slotFree, holdLock
- `internal/driftengine/verify_test.go` lines 20-135: fakeChair, gateLoopSeats and the vars and constants the verify fixture uses
