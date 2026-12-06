```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fixer's changed code and tests (fix-code-correctness lens).

**Findings**

1. LOW: `internal/reedengine/strandplan_test.go`, doc comment of `TestLogColdAddAttribution_NamesTheSocketAndSessionOnlyWhenTheAddBooted`.
   - The new text says the `AddStrandUnless` wiring "needs a real cold boot, which no scripted tmux carries".
   - The fixer never verified that claim; the review marked it unverified.
   - The boot path in `lifecycle.go` (`spawnSession`) sends `e.tmux.run(argv[...new-session...])` when `e.toldTmux` is set, so a fake can see the spawn.
   - Evidence is in my context: `spawnSession` and `sessionSubstrateLocked`, read earlier in this session. The remaining boot answers (selvage pane, reconcile) were not tried.
   - The comment states as fact something the fixer only found hard to script. Soften it to "is not pinned" without the claim about scripting.

2. LOW (disclosure, not a code defect): the restored tier2 assertions were not red-checked.
   - They are the Resume newest-own-window check, Alt+Left, the lit-follow keep-window/no-jump check, the zoom check, `ParseErrorBoots…`, `UntargetedDestroyUnattached` and the cold-add Selvage-pane check.
   - They passed green on the farm (20 and 18 passed, 0 skipped).
   - The fixer-report should say they were restored from base text and not broken-and-rerun.

**Checked, no defect**
- `TestJoinGroupWindowLocked`:
  - Each of the four rows gives the expected split count (1, 1, 0, 1).
  - `mustNotCall("select-layout")` is registered only on error rows.
  - The refused row (answer `%5` equals the first pane) errors after one split.
- `TestOpenOwnWindowLocked`:
  - The new rows give the expected option order: own, color, unseen, with group last in `markOwnWindowLocked`.
  - The Windows filter drops only `@lym_unseen=1`.
  - The overview row with a segment stays colorless.
- Down corrupt-state row:
  - The state file is written before `Down`, and its deletion is asserted before the early `return` on the no-marker path.
  - The corrupt-state asserts are skipped for the other rows.
- The tier0 red-checks fail with the breaks in place: group value, hook text, kill-session target. The `@strand_colour` color break is covered by the three new segment rows.
- The `TestProbeCapability` call-order change was reverted, so `probe_test.go` matches base again. The `-V`-then-`list-commands` test is kept, so the socket-routing property is still pinned.
- Watchdog split:
  - `watchdogIntegrationEngine` still composes build and boot for its other callers.
  - Building the pair engine before the wait changes nothing else.
  - `Up` and the cleanup stay inside the window.
- The resize-hook file is `!windows`; its helpers are package-level in files with no Windows-only constraint, and `ownwindow_integration_test.go` still uses its remaining imports. I could not compile for Windows here, so that part is unverified.

I made no further tool calls and created no throwaway repositories.
