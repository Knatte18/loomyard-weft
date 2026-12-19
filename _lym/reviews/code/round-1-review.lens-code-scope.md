```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each diff change to a decision and each decision to the changes that build it.

**Changes → decision**

| Change | Traces to |
|---|---|
| `verbfamilies_test.go`, tier0 sequence pins and folded subtests | D2, D5, arbiter entry (cards 1, 11) |
| `planShellEpisode` (`windoworder.go`) and its table | D2 (card 2) |
| `windowtarget.go` uses `shellWindowOf`, with the strands-window table | D2 (card 3) |
| `generation.go` staged classification and table | D2 (card 4) |
| `TestPruneWindowGroups`, `TestPinArgvs` | D2 (card 5) |
| reedengine rig, `realtmux_pty_{linux,other}_test.go` | D4, pty-rig entry (card 6) |
| The reedengine family flows, their old files deleted | D5, D7 (cards 7–10) |
| reedengine tier0 deletions and folds, `TestCheckTmuxFloor…` move included | D7, arbiter entry (card 11) |
| `placementModeFrom`, `windowHubOf`, `windowTitleFallback`, `retileSlug` and tables | D3 (card 12) |
| `tentedRemoveFlagRefusal`, `TestTentedRefusals`, `TestValidateVerbFlags` | D3 (card 13) |
| reedcli rig | D4 (card 14) |
| Window, recovery, lifecycle and watchdog flows | D6 (cards 15–18) |
| reedcli deletions | D7, per-package deletion entry (card 19) |
| `SANDBOX-REED-SUITE.md`, `shuttle-reed.md` test names | forced by the renames and deletions |

No change is unrequested.

**Decision → changes**

- **D1:** every extraction stays in its own package.
- **D2:** cards 1–5.
- **D3:** cards 12–13.
- **D4:** cards 6 and 14.
- **D5:** cards 1 and 7–11.
- **D6:** cards 15–18, incompletely for the tier0 set (finding 1).
- **D7:** cards 7–11 and 15–19.
- **D8:** the figures in card 19's commit message.
- **Deletion by redundancy report, one card per package (the record holds this entry twice):** cards 11 and 19.
- **Tier tags and scratch output file:** the runs quoted in the commits of cards 11 and 19.
- **Pty rig in three files:** card 6.
- **Arbiter, tier0 folding:** card 11.

**Findings**

1. **MEDIUM, class `scope`.** Location: `internal/reedcli/cli_test.go:68`.
   - **Summary:** reedcli keeps tier0 test functions of no admitted kind.
   - **What the answer key asks:** the acceptance criteria limit reedcli's tier0 functions to D6's kept tier0 tests, the D2/D3 tables, existing tables of pure functions and source scans. D6 names the existing tables, `TestRunBarPush_…`, `TestWatchdogCmd_ExitsZeroBeforeOrInsteadOfLooping` and `TestRemoveDetach`.
   - **Survivors that are neither tables of pure functions nor named flows:**
     - `TestCommand_NotAGitRepo` (`cli_test.go:68`).
     - `TestCommand_Down_IsNotRefusedInBolt` (`cli_test.go:140`).
     - `TestWatchdogCmd_FailsOnAnUnusableLockPath` (`watchdog_test.go:1059`).
     - `TestWatchPaneOOMKills_PostsANewKillOnceAndStopsWithItsContext` (`oomnotice_test.go:196`).
     - `TestWaitPIDGone_GivesUpAtCap` (`removename_test.go:81`), which also tests `reedengine.WaitPIDGone` from reedcli.
   - **Why they survived:** card 19 (`_lym/plan/19-reedcli-redundancy-cut.md`, steps 2–4) deletes only report-removable and D7-named tests. It has no fold step like card 11's step 4, and the arbiter entry covers reedengine only.
   - **Fix direction:** fold each as a row or subtest into a kept table or flow, or delete it where one already holds its rule.

Outside my lens: the header of `internal/reedcli/cli_test.go` (lines 4–6) still says the round-trip lives in `smoke_test.go` behind a build tag, though that file is now the rig. `TestCommand_Switch_RefusesBadFlagsAndNeedsNoRepository` now checks only `button`.

Tool calls (5):
1. Cards 11 and 19: the manifest had only the plan overview, and I needed their keep lists.
2. Heads of reedengine tier0 tests: only their names were in context.
3. Diffs of `cli_test.go`, `removedetach_test.go` and `removename_test.go`: those pieces were left to the forks.
4. Bodies of three reedcli tier0 tests: only their names were in context.
5. Grep for table loops in the remaining tier0 tests: needed to tell tables from single-case tests.
