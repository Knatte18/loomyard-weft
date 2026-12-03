---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "missingToolSkip now reads `\\bnot (?:found )?(?:on|in) \\$?PATH\\b|\\bno \\S+ (?:binary |program |found )?on PATH\\b` and matches every PATH wording the repository's skips print, among them `tmux not found on PATH`, `sh not found on PATH`, `tmux not found in PATH or LYM_REED_TMUX` (internal/reedcli/smoke_test.go:64), `no bash found on PATH` and the lookup error `executable file not found in $PATH` that the `configured multiplexer binary %q not found: %v` skips carry. TestCounters' rows TestD and TestE pin the added forms, and doc.go and the regex's doc comment name them."
  - id: F2
    status: resolved
    answer: "farmRerunCause returns the tool-skip cause only for `ExitCode == 0 && !TimedOut`, so a failed or timed-out farm attempt stands, report prints its summary line with `host farm:<machine>`, and tierFailedRun carries record.Host into the failure report. TestFarmRerunCause has rows for both standing cases, and the runFarm doc line and doc.go say a passing attempt."
  - id: F3
    status: resolved
    answer: "TestGateTest_GreenRecordCarriesAndRecordsOnlyACleanLivePass gains a subtest whose stand-in prints a go-json skip with `dotnet is not on PATH` under a gate with a fresh tier fingerprint. It asserts both calls run the tier live and the green record's entry count is unchanged, so dropping `!end.toolSkipped` in runGreenAware would fail it. The test passes through lym gate test on this tree."
  - id: F4
    status: resolved
    answer: "goJSONCounter keeps latestLines per in-flight test, set on every non-status output and dropped on pass, fail and skip; the skip branch matches that line alone. TestCounters' TestC row, an earlier `git is not on PATH, falling back` line before a `needs tier1` skip, pins that it is no tool skip. latestLines is kept apart from the bounded kept lines, so a reason past failureKeptLines is still read."
  - id: F5
    status: resolved
    answer: "toolSkipLine takes the run's exit code and says `so its pass is not carried` for exit 0 and `so those tests did not run` otherwise; report passes record.ExitCode."
  - id: F6
    status: resolved
    answer: "mergeCopies appends each copy's toolSkips, so a --copies run sets runEnd.toolSkipped and prints the tool-skip line."
---

All six prior findings are resolved, and this incremental round raises no BLOCKING finding on a changed hunk.

The tier1 gate run of `TestGateTest_GreenRecordCarriesAndRecordsOnlyACleanLivePass`, `TestCounters`, `TestFarmRerunCause`, `TestRenderFailureReport` and `TestSummaryLineShowsTheSlotWaitAlone` passed: 65 discovered, 65 passed.

On the focus questions:

- `missingToolSkip` matches every PATH-worded missing-program skip found in the repository's tests by grep, and no other skip found that way.
  The farm tests' own `skipped inside a farm run: …` reasons do not match it.
- The skip branch matches the test's latest non-status line, which for a `t.Skip` is its reason.
  The `--- SKIP` line is a status line and is dropped.
- A failed, non-zero or timed-out farm attempt with a tool skip stands.
  Its summary line names `host farm:<machine>`, its failure-report entry names the farm machine and `--host farm`,
  and the tool-skip line names `--host local`.
- `toolSkipLine`'s text holds for a passing run, which runGreenAware does not record, and for a failed run.

## Rejected

These are below BLOCKING, so an incremental round does not raise them.
They are listed for the record:

- doc.go's list of matched forms names `no <program> on PATH` and `no <program> found on PATH` but leaves out `no <program> binary on PATH`.
  internal/testkit/tmuxrec/recordings_realtmux_test.go:62 and internal/boardengine/spawn_linux_test.go:30 print that form.
  The regex's doc comment and the change description do name it.
- Some missing-program wordings carry no PATH word, and the regex misses them:
  internal/planglyph/delta_integration_test.go:32 prints `git binary not found on this machine`.
  Windows' lookup error, `executable file not found in %PATH%`, is missed too.
  A local pass with such a skip would still be recorded green.
- In a `--copies` run every copy adds its own tool skips, so one skipped test is counted once per copy in `describeToolSkips`' count.
- The `toolSkipLine` doc comment's phrase "whose tests skips skipped" is garbled.
