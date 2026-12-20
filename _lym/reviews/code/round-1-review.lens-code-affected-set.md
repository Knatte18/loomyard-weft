```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens of the viewcli test fold.

**Per change, the set I found and whether the diff covers it**

1. **Two tests renamed and merged into `TestViewHalts_HeaderSwitchesAndInboxActionsAct`.**
   - I searched the tree, leaving out `.lym/`, `_lym/` and `.scratch/`, for the old names `TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal` and `TestViewHeader_SwitchesWriteTheirSettingsAndHoldTheReexec`. Nothing names them, including allowlists, testtiming keeps, docs and `gate.yaml`. Covered.
   - `docs/benchmarks/test-package-cost-ranking.md:68` still gives viewcli as 493 processes, 482 git calls and 12 tests. It is a measurement report, which the prose rule exempts. Not a finding.
2. **Shortnames `acted` and `headed` became `halts`.** No `/h/acted` or `/h/headed` route is left anywhere. Both helpers use `/h/halts` throughout. Covered.
3. **`header_linux_integration_test.go` now holds no test function and drops `tiergate`.**
   - Under PATTERN-test-speed, a support file holds no test function and names no tier. It now meets that, and the tier lint skips such files. Covered.
   - Its file header (`header_linux_integration_test.go:3`) still says it drives the header and its switches, which `checkHeaderSwitches` does. Covered.
   - The `actions_linux_integration_test.go` file header was updated to name both halves. Covered.
4. **`seedRun` now uses `AddPairWith(..., SkipPush: true)` and gains a comment.**
   - Callers are `seedHaltedRun`, `TestListHubs` (halted-run, review-run, owned-run) and `TestRunPanels_ShowARunsRowsAndRecords`.
   - The only run that reads origin is owned-run, through `pushedRecords` and `readPushedAt` behind `inputs.OwnedElsewhere` at `runs.go:82-83` and `runs.go:105-106`. `TestListHubs` at `hubs_test.go:94-99` commits, pushes with `CoalescePushBothAt` and fetches it itself, so the comment's claim holds.
   - Under SkipPush, `warpDefaultBranch` changes only in the `AdoptLocal` path (`addadopt.go:53`, `add.go:486`), which `seedRun` never reaches. Covered.
5. **Rule documents.** No PATTERN entry describes these tests or `seedRun`, and the directive declares no PATTERN changes. Nothing to land.
6. **Commit messages and departures.** The one commit, e27103daad, has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and its claims match the diff. Covered.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. I grepped the benchmark doc and the tree for the changed file names, and `viewcli/doc.go` for test mentions. The manifest had searched for the old test names but not for doc or allowlist entries naming these files.
