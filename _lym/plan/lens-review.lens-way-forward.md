```yaml
lens: way-forward
outcome: reported
```

I reviewed the 20 cards and the overview for failure and recovery ends. I found four defects: one BLOCKING, two MEDIUM, one LOW.

**Findings**

1. **MEDIUM — the redundancy report in cards 9, 14 and 20 never runs a `tier1` test, so its "after" proof cannot judge the `tier1` cut.**
   - Each cut card runs `go run ./cmd/testtiming -redundancy -tags integration,tmux …`, and its step 5 calls the second run the proof that no deleted test held a rule alone.
   - `tierSelection` (`cmd/testtiming/main.go:220-228`) skips every tag that does not start with `tier`. With no tier left, the selection is `tier0` (`main.go:195`, `main.go:243-247`).
   - So `LYM_TEST_TIER` is `tier0`. Every `tier1` test is skipped and lands in the report's "no coverage" list. That includes the new hook tables of cards 13 and 19, the cut `TestRunSandboxProbe` and the remaining tests of `hookcmd_integration_test.go`.
   - The proof step cannot tell whether a deleted `tier1` test held a rule alone.
   - Fix: use `-tags tier0,tier1,tier2`, or drop `-tags` so `defaultRedundancyTags` applies (`cmd/testtiming/redundancy.go:19`). The decision record spells the command with `integration,tmux`, so ask the parent to record the corrected tags.

2. **MEDIUM — card 9, 14 and 20 step 5 names no next step when the after report shows a deleted test was the only holder of a rule.**
   - The report is called "the proof", but the cards do not say what to do when it fails.
   - Fix: add the step. Restore the test, or move its case into a row of the kept test, then run the report again.

3. **MEDIUM — card 20 step 7 has two gaps.**
   - "A failing call is run again" only helps with a transient failure. A real test failure fails the same way on every retry, and the card names no fix-then-rerun step.
   - Nothing says what happens if `claudeengine` or `codexengine` ends with more processes than before.
   - Any later Code-Review or fixer change to the four packages makes these figures stale. D7 wants them read right after the run's own last whole-package `tier1` call. Putting that call in card 20 does not make it the last one.
   - Fix:
     - A failing call is fixed in the package it names, then run again.
     - A process count above its before figure goes back to cards 13 or 19 for fewer per-row commands.
     - The after call is repeated after the run's last change, and only that one counts.

4. **BLOCKING — card 13 breaks the Windows build of the test files.**
   - Card 13 moves `requireProcessGone` and `pluginHookDeadline` into `hookcmd_integration_test.go`. That file has no build constraint (`internal/shuttleengine/claudeengine/hookcmd_integration_test.go:1-6`).
   - `requireProcessGone` calls `syscall.Kill` and `syscall.ESRCH` (`pluginhook_integration_test.go:14,104`). The file it comes from builds `!windows` only, and both names are unix-only.
   - The card's "not generated on Windows" skip happens at run time, so the Windows compile still fails.
   - Fix: keep those helpers, and the plugin-hook rows' unix-only parts, in a `!windows` file of the package, or give the table's file a `!windows` constraint.

**Per refusal**
- Card 2: the gate entry contract problems keep `gateEntryError` and the existing `shuttle: gate: %w` way forward at the same sites. Progresses.
- Card 17: the sandbox probe's did-not-run and cannot-start errors keep `launchSandboxMode`'s way-forward texts (`sandbox.go:79,85`). Progresses.
- Cards 9, 14, 20 step 2: a candidate no kept row holds becomes a row of the kept test. Progresses.
- Card 20 step 7: see finding 3. Does not progress for a real test failure.

**Tool calls**
1. Read `redundancyTags` and `defaultRedundancyTags` in `cmd/testtiming/redundancy.go`: the context held the flags but not how tags become a tier.
2. Read `resolveTags`, `tierSelection` and `exportTierSelection` in `cmd/testtiming/main.go`: to confirm `integration,tmux` selects no tier.
3. Read `goTestTags` and `offlineTier` in `cmd/testtiming/main.go`: to confirm the empty selection falls back to `tier0`.
4. Read the header of `hookcmd_integration_test.go` and grepped `pluginhook_integration_test.go` for `syscall`: to check whether the helpers card 13 moves are unix-only and whether the target file has a build constraint.
