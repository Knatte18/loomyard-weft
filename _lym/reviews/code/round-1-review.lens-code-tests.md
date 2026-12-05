```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that pins it, and flag narrow or redundant tests.

**Per critical behaviour, the test that pins it**

- **A resume sets `SkipSkillLoadTurn`, so no skill-load turn runs.** Pinned by `TestStart_ResumesTheRecordedSession`. Every `SourceResume` row checks `!launched.SkipSkillLoadTurn` (`internal/orchcli/start_test.go`, diff hunk at 1675).
- **A fresh launch and a launch from the last handoff keep the skill-load turn, including the no-transcript fallback after a failed resume.** Pinned by the same test. The `SourceFresh` and `SourceLastHandoff` branches check `launched.SkipSkillLoadTurn` is false, and the `noTranscriptErr` rows reach both.
- **The `SessionHeldError` retry keeps `SkipSkillLoadTurn`.** No assertion pins this. The held-retry test (`internal/orchcli/start_test.go:1734-1800`) checks only `TranscriptCopied` per spec. The retry reuses the same `spec` value, so this is one branch case, not a critical behaviour, and it is no finding.
- **The restart pointer names the role file only when the start's render changed one.** Pinned by `TestStart_ResumesTheRecordedSession`: the `roleCurrent` row against the other resume rows, through `strings.Contains(launched.Prompt, RolePath) == c.roleCurrent`.
- **`RenderRoleFile` reports a change after a hand-edited on-demand file.** Pinned only by `TestRenderRoleFile_ReportsWhetherItWroteAFile`.
- **The restart stencil renders to one line, and a multi-line override is refused.** Pinned by `TestRenderPointers_OneLineNamingTheirPaths` and `TestRenderPointers_MultiLineOverrideFails`, each with a new row.
- **`writeFilled` leaves an unchanged file alone, and the file's text stays correct.** Not critical, since it loses no data and corrupts no record. Content correctness is still held by `TestRenderFiles_WriteWithoutLeadingComment` and `TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt`.

**Findings**

1. **LOW, consistency.** `internal/orchengine/prompt_test.go`, the new `{"restart", …, []string{"resumed"}}` row in `TestRenderPointers_OneLineNamingTheirPaths` (diff line 188 of piece 004).
   - Summary: the row asserts the word "resumed" from the stencil's static prose. That is a new assertion on stencil prose, which the test-economy bullet forbids.
   - Fix: make the row's expected list `nil`, as the "compact focus" row does.
   - Evidence: `004-internal-orchengine.diff:188`.
2. **LOW, consistency.** `internal/orchengine/prompt_test.go`, `TestRenderRoleFile_ReportsWhetherItWroteAFile` (diff lines 159-178).
   - Summary: this is a narrow per-helper test. Its first two steps are already pinned at the public surface by `TestStart_ResumesTheRecordedSession`: the `roleCurrent` row covers a render over current files reporting no change, and the default resume rows cover a first render reporting a change. Only the hand-edited on-demand file step is unique.
   - Fix: fold that one step into `TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt`, which already renders into the same layout, and drop the new test.
   - Evidence: `004-internal-orchengine.diff:159-178`; `003-internal-orchcli.diff:85-86, 126-130, 150-151`.
3. **LOW, consistency.** `internal/orchengine/prompt_test.go`, the added post-loop assertion that `RenderRestartPrompt(dir, testRolePath, false)` names no role file (diff lines 196-198).
   - Summary: `TestStart_ResumesTheRecordedSession`'s `roleCurrent` row already pins this behaviour at the public surface: the prompt does not contain `RolePath`.
   - Fix: drop the assertion.
   - Evidence: `004-internal-orchengine.diff:196-198`; `003-internal-orchcli.diff:150-151`.
4. **NIT, consistency.** `internal/orchcli/start_test.go`, the `SourceResume` branch (diff lines 139-149).
   - Summary: the expected prompt is computed by calling `orchengine.RenderRestartPrompt`, the same render the code under test calls. The prefix check therefore passes by construction on the pointer's text, as the replaced reload-pointer check did.
   - Mitigation: the added role-path containment check and the `SkipSkillLoadTurn` check are independent of that render, and `prompt_test.go` pins the render itself. So this costs only the prefix check's independence.
   - Evidence: `003-internal-orchcli.diff:139-149`.

I created no throwaway repositories and committed nothing.

Tool calls:
- One grep and read of `internal/orchcli/start_test.go` (held-retry rows around 1734 and resume table rows 1555-1600), because my context lacked the held-retry test and the unchanged rows of the resume table.
