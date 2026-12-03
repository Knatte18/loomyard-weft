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
---

## Changes

Commits: F1, F2, F4 and F5 share `counters.go`, `farmroute.go` and `doc.go`, so they form one group; F3 and F6 each stand alone.
A later commit adds the `$PATH` form F1's self-check found.

- **F1** (`counters.go`, `doc.go`, `counters_test.go`, change description): `missingToolSkip` is now `\bnot (?:found )?(?:on|in) \$?PATH\b|\bno \S+ (?:binary |program |found )?on PATH\b`.
  Beyond the proposal it also matches `$PATH`, so the Go lookup error `executable file not found in $PATH` counts, as `internal/reedengine/stopserver_integration_test.go:22` prints it (fork finding, below).
  The `TestCounters` tool-skip row gained `tmux not found on PATH; ...` (TestD) and the lookup-error wording (TestE), both expected in `wantToolSkips`.
- **F2** (`farmroute.go`, `doc.go`, `farmroute_test.go`): `farmRerunCause` returns the tool-skip cause only when the attempt exited 0 and did not time out.
  Two `TestFarmRerunCause` rows pin that a failing and a timed-out attempt with a tool skip stand.
  The `runFarm` doc and `doc.go` say a passing attempt.
- **F3** (`test_integration_test.go`): the stand-in prints go-json events of one test skipping with `dotnet is not on PATH` under the new `helperToolSkipEnv`.
  A new step of `TestGateTest_GreenRecordCarriesAndRecordsOnlyACleanLivePass` runs a gate over tier0 twice with it,
  asserting each call runs the tier live, prints no carried line, and leaves the green record's entry count unchanged.
  It uses a fresh tier0 declaration so an earlier green entry cannot carry.
- **F4** (`counters.go`, `counters_test.go`): `goJSONCounter` keeps each in-flight test's latest non-status line in `latestLines`, and the skip event matches it alone.
  The row gained TestC, which prints `git is not on PATH, falling back` and then skips with `needs tier1`, and is expected absent from `wantToolSkips`.
- **F5** (`farmroute.go`, `run.go`): `toolSkipLine` takes the run's exit code and says `so its pass is not carried` only when it is 0, else `so those tests did not run`.
- **F6** (`copies.go`): `mergeCopies` appends each copy's `toolSkips`.
- A gate pass over comment style then found wrapped or over-long comment lines in `counters.go`, `doc.go` and `test_integration_test.go`.
  They are rebroken one sentence per line, with no change to their content.
- `_lym/landing/summary.md` updated to match, and `lym loom validate-description` accepts it.

Red-checks, each by breaking the code, running the test through `lym gate test`, and restoring (`git diff` empty after each restore):
- `TestFarmRerunCause`, the failing and timed-out rows: failed with the `ExitCode == 0 && !TimedOut` condition removed.
- `TestCounters` tool-skip row: failed with the old pattern and with the match over every kept line, applied together, so it shows at least one is caught.
  After the last change, the `$PATH` row failed again alone with `\$?` removed (2 failed: the row and its parent).
- `TestGateTest_GreenRecordCarriesAndRecordsOnlyACleanLivePass`, the new step: failed with the `!end.toolSkipped` guard removed, the second call printing `tier0 all carried`.
- F5 and F6 changes have no test of their own; neither guards data or run state.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-consistency: LOW, the `tmux not found: %v` wording of `internal/reedengine/stopserver_integration_test.go:22` (a lookup error ending `not found in $PATH`) was unmatched; fixed, by widening the pattern to `\$?PATH` with a test row.
- fix-proposal: reported, no findings.
- fix-affected-set: reported, no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
