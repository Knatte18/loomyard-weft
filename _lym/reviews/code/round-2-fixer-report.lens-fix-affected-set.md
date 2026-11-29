```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set lens over the sets behind F1 (fabric test size, cut tests and their references) and F11 (process-global state that `TestTakeOverRun` touches).

Left unchecked: none (F1 and F11 both checked). For F1, I did not re-verify each holder named in the commit message by running or searching for it.

**MEDIUM: the new comment above `TestTakeOverRun` (`internal/fabricengine/takeoverrun_integration_test.go`) still omits one process-global the test installs.**
- The row `APauseHoldsTheTakeoverWithoutAnyTeardownOrPushLockAndTheEntryStillLands` calls `fabricengine.PassingPauseGateForTest`.
- That helper calls `pauserecord.InstallGate` (`internal/fabricengine/export_test.go:1159`), which "stores g as the process's network gate" (`internal/pauserecord/hold.go:334-337`).
- The comment names only the run-records paths, the run locks, `takeoverBeforePushHook` and `archiveTagPushHook`.
- F11's fix asks it to name all the process-global state the test touches. The review's own list missed the gate.

F1, no findings:
- The net over the three packages is 2611 added, 2664 removed (-53).
- My search of `internal`, `tools`, `sandbox`, `cmd` and the stand-in inventory found no remaining reference to the deleted tests or helpers that I searched for.
- Outside the fix: `internal/landingshed/publish_integration_test.go:3` says `mergein_integration_test.go` covers a "byte-identical conflict shape across both sides". The file as the parent read it before editing held no such test, so the comment was stale before this change.

Tool calls (4):
- Read the pause-gate and hook helpers and `newPairFixture`: my context held only a slice of `export_test.go` and not the fixture's file.
- Ran the numstat and searched for dangling references: the parent had only a diff stat from before the commit and had not searched after the cuts.
- Read `pauserecord.InstallGate` and `newFailureFixtureAt`: neither was in context. The fixture installs no global.
- Read `TakeOverSnapshotForTest`: its body was not in context. It sets no package state.
