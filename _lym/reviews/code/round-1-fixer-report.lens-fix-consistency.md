```yaml
lens: fix-consistency
outcome: reported
```

No findings that make the code wrong. The change set leaves two stale siblings.

1. **LOW**, `internal/shuttleengine/claudeengine/doc.go:70` and `_lym/landing/summary.md:34`.
   - Summary: both still say "a resume probe and a transcript read only read the row, and read a worktree with none as `default`".
   - Evidence: `resumeConfigDir` now calls `launchConfigDir`, which runs `decideRow(rowAtLaunch, c.accountSetting)` and so resolves the setting for a worktree with no row.
   - The updated `TestClaude_ReadersOfTheRowWriteNothing` expects `wantResumeDir: 1` for a no-row task, not the default directory.
   - The probe still writes nothing, but "read the row" and "none as default" no longer hold for it.
   - The transcript reads (`resolvedConfigDir`) still do.
   - The fixer did not touch `doc.go`.
   - `summary.md` is the change description, which F3 already edited.

2. **LOW**, `internal/shuttleengine/claudeengine/accountrow_test.go`, subtest `AWorktreeWithNoRowReadsAsTheDefaultDirectoryAndWritesNoFile`.
   - Summary: the name says the readers give the default directory, but the same subtest now asserts the resume probe gives account 1's directory.
   - Evidence: `{name: ..., wantAccountDir: 0, wantResumeDir: 1}`.

Tool calls (1 of 6 used):
- Read: one grep for "without writing", "resume probe" and "reads as default" across `internal`, `docs`, `pattern` and `_lym/landing`. I used it to find sibling text my context lacked, such as `doc.go` and the `summary.md` line 34 wording.
