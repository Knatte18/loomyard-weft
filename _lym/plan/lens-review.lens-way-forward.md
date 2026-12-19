```yaml
lens: way-forward
outcome: reported
```

Way-forward lens on the test-cut-reed plan: three defects, one MEDIUM and two LOW.

1. **MEDIUM — Cards 11 and 19, step 5, the after-run check that is supposed to restore a wrongly deleted test.**
   - **Defect:** the step that should catch a wrongly deleted test can never fire. Step 5 restores "a deleted test now reported as covering a block no other test covers". The after-run never reports a deleted test, because it only judges the tests that still exist. So this check is always empty, and the proof that the added-after-Discussion decision asks for is never actually produced.
   - **What the tool offers instead:** the before-run's `Removable` set is the only set the tool says may be deleted together. Its `verdict.removable` doc comment says "deletable together with the other removable tests" (`cmd/testtiming/redundancy.go`). A test that is a `candidate` but not `removable`, deleted alongside the others, can leave a block that no kept test covers. Neither report shows that.
   - **Second gap:** card 19 step 3 deletes D7's named tests "whatever the report says". These are `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand`, `TestSmokeSwitchDeclinesStencilSeedPass` and the rule cases of `TestStatus_ReportsRetiringPerStrand`. No step checks them against the report at all.
   - **Fix:** step 5 should check that every report-driven deletion was in the before-run's `Removable` set and restore any that was not. It should also say that the D7-named deletions rest on the kept subtests or rows the card names, not on the report.

2. **LOW — Card 14, `deferHubRelease` losing its `os.Chdir` calls.**
   - **Defect:** the card says that only `TestSmokeClaudeResumeRecallsCodeword` still changes the working directory into the hub. That is false until cards 16 and 19 land:
     - `TestSmokeCrashRecovery` calls `t.Chdir(h.PrimeWorktree())` (`smoke_resume_test.go:95`) until card 16 deletes it.
     - `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` calls it (`smoke_lifecycle_windows_test.go:34-36`) until card 19 deletes it.
   - **Impact:** the release itself still works. Each of these tests calls `deferHubRelease` before `t.Chdir`, so the cwd restore runs first (cleanups run last-in, first-out). The Windows rename probe therefore never sees the process sitting inside the hub.
   - **Fix:** name all three tests in the Intent, or state the ordering rule they all follow.

3. **LOW — Cards 11 and 19, step 1, the redundancy run.**
   - **Defect:** `go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 …` starts tier2 tmux servers outside `lym gate test` and its memory caps. `PATTERN-test-speed` says tests run through `lym gate test`.
   - **Shell guard:** the guard's tier2 row only matches the shape `go test … -tags …tier2` (`internal/shellguard/rows.go:559`), so this `go run` is not refused by that row. But the cards give no next step if the coder's session refuses it anyway, for example through the hub's `refuse_raw` list.
   - **Status:** the parent's recorded decision orders this command. The cards should still name the way forward on a refusal: ask the parent or orch to run the report, then paste in its stderr line and candidate list.

Every other refusal and recovery step the cards add leads to a step that can succeed from the state it leaves:
- `tentedRemoveFlagRefusal` keeps today's wording, which names `lym reed remove <guid>`.
- `tentedRefusal` still points to the host shell.
- The orphan session's named remedy is unchanged.

Tool calls I made, and why my context lacked each:
- Read `smoke_resume_test.go:201-215` and `smoke_lifecycle_windows_test.go:29-45`: I needed the order of `deferHubRelease` and `t.Chdir` to judge card 14's release step.
- Grepped `internal/shellguard` for `testtiming` and `go run`: I needed to know whether cards 11 and 19's report command could be refused.
- Read `internal/shellguard/rows.go:545-566` and searched for the `refuse_raw` config: I needed the exact shape of the go-run refusal row.
