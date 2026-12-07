```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds, find the test that would fail if it broke, and flag narrow or redundant tests.

**Critical behaviours and the tests that pin them**

1. **Raddle-File refuses an unapproved proposal in parent mode** (otherwise unapproved work lands on the board): pinned by `TestRaddleFile/AFailureAtFilingSendsTheProposalBackAndDeletesItsOutputs/AParentModeProposalWithNoApproval` (`internal/loomshed/raddlefile_test.go:364`). Parent mode has no row for a proposal edited after approval. That case runs through the same `AwaitsApproval()` branch the interactive row covers, so it is a single uncovered case and no finding.
2. **Halts and full record parent mode without reading `loom.raddle.auto_approve`; off follows the key:**
   - `TestRaddleModeAt` (`internal/loomengine/raddletable_test.go:121-157`), with `wantReads` 0 at halts and full.
   - On a real hub: `TestRunAutonomy_ForcesTheRunsKeysOverARealHub` (`internal/loomcli/autonomy_integration_test.go:117-123`).
3. **The mode is recorded once and never changes mid-run** (run state): pinned by `TestRaddleWrite/RecordsTheModeAtTheFirstCallOnly...`, including the `Parent` row and `modeCalls == 1` (`internal/loomshed/raddlewrite_test.go:101-135`).
4. **A return or goto in parent mode clears the approval and keeps the proposal** (a stale approval must not file a revised proposal): pinned by `TestRaddleWrite/.../ReturnInParentMode` (`raddlewrite_test.go:1107` in the diff).
5. **The cold store is skipped in parent mode** (the propose verb owns it): pinned by `TestRaddleWriteEnvStoreCold/ParentModeSkips` (`internal/loomcli/raddlewiring_test.go:77`).
6. **The parent-mode seat's output is the approval record**, so the session cannot end on the proposal alone: pinned by `TestRaddleTable`'s output check, where `tt.mode != RaddleModeAuto` covers parent (`raddletable_test.go:64-69`).
7. **The notice line names whose approval it waits for** (the orch role matches on it): pinned by `TestRaddleProposeVerb/TheNoticeAndNoteNameWhoseApprovalTheProposalWaitsFor` (`internal/loomcli/raddleverbs_test.go:227-252`).
8. **`ApplyAutonomy` turns `Raddle.AutoApprove` off at halts and full:** pinned by `TestApplyAutonomy` (`internal/loomengine/config_test.go:1309-1340`).
9. **The settlement-table row reads orch at halts and full:** pinned by `TestDecide_ActionRows` (`internal/stopclass/stopclass_test.go:151`).
10. **The setting lookup no longer forces the loom key:** pinned by `TestAutonomySettingLookup/AutonomyLeavesRaddleAutoApproveToTheLookup` (`internal/loomcli/autonomy_test.go:41`).

Every critical behaviour has a test that would fail if it broke.

**Findings**

- **LOW, `consistency`, `internal/loomengine/raddletable_test.go:94-96`.** The new block `if tt.mode == RaddleModeParent { wants = append(wants, "lym creel post --parent --expect-reply", "your parent's explicit approval") }` is an assertion on static prose, and it is redundant. The same test's `wants` already holds the whole `raddleModeRules(tt.mode, …)` text (line 90), and that text contains both phrases. The loop at lines 103-107 already checks that no other mode's text is present. Fix: drop the block.

No narrow tests that one broad test should absorb: the new rows extend the existing table tests, and `TestRaddleModeAt` is the one table test of a new exported function.

Tool calls: none. Everything came from the inherited context.
