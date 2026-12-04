```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens. I looked at what the diff's changes force outside the lines it touches.

**Per change, the set found, and whether it is covered:**

1. **`TestWorktreeSeam_CloneAndPullVerbs`: `NewHub` ×3 → `CopyHub`, comment now "copied before the seam is installed"**
   - `pattern/PATTERN-test-isolation.md:241` says "A test that installs a process-global seam takes its copies before installing it". Covered: all three copies come before `fabricengine.InstallWorktreeSeam` (`worktreeseam_integration_test.go:40-59`), and the comment reads true.
   - The test's doc says it runs without `t.Parallel` because of the process-wide seam (`worktreeseam_integration_test.go:31`). Covered: still true.
   - The file header (lines 1-3) does not mention how the hubs are built. Covered.
2. **`TestCommand_HubWithoutItsBoltNamesTheResetClone`, the two-repository rows: `NewHub` → `CopyHub`**
   - The refusal strings are built from `h.Container`, `h.Path`, `h.RecordsBare` and `h.CodeBare`, which `hubAt` rebases (`internal/hubforge/template.go:528-537`). Covered.
   - The file header (lines 1-3) is shape-agnostic. Covered.
3. **`TestCommand_PullHubFromATaskPair`: one-pair template → plain copy plus `AddPair(t, h, "task")`**
   - No other `internal/fabriccli` test uses `TemplatePairSlug` or `Pairs:` (repo-wide grep). The commit message's claim that "the binary builds no one-pair template" holds.
   - `TemplatePairSlug` and the `Shapes()` doc in `internal/hubforge/template.go:34-60` describe the shape set, not its users. Covered.
   - The file header (`hubpull_integration_test.go:1-3`), "runs from a task pair of a hubforge hub", is still true.
   - `docs/research/speed/tier1-test-revision-2026-11-06/report.md:236,302` names the old `TestRunCLI_PullHubFromATaskPair` timing. That is a dated measurement report, which the prose rules exempt. Covered.
4. **Commit messages and departures**
   - One commit, `5f84da689`, with no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: the change is test-only, keeps every assertion and fixes no bug.
   - "Five fresh clones" matches the five `NewHub` calls replaced (3 + 2).
5. **Declared PATTERN changes**: the directive declares none, so there is nothing to land.
6. **Stencil wording**: no stencil changed. Not applicable.

**Findings**: none.

Tool calls:
1. A grep of docs and the patterns for the changed test names and `NewHub`/`CopyHub`, to find descriptions of these tests that the manifest did not cover.
2. A read of `pattern/PATTERN-test-isolation.md:215-250`, the background's hub-fixture rules on seams and copies, which the manifest lacked.

I created no throwaway repository.
