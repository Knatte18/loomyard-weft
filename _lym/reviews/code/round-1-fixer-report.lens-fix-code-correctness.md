```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1 change (omitted CLAUDE.md item in `claudeFileCandidates`) through the code-correctness lens.

No findings.

Traces I ran from context:
- **Marked override, `workDir` is the root, `CLAUDE.md` present:** `claudeFileIsUnread` returns false, so `pointed` is false and `heddleRendered` is true. The branch emits an omitted item with a Reason, which the manifest's `Verdict` lists. This matches the gate output.
- **Unmarked or absent override, or an unreadable one:** `heddleRendered` is false, so the old `claudeFileCandidate` path runs. The result is native, or delivered when pointed. The two `unmarked` test rows confirm it.
- **`CLAUDE.md` in an ancestor directory:** `dir != launched.workDir`, so the old path runs. Its behavior is unchanged.
- **Branch condition against `claudeFileIsUnread`:** `claudeFileIsUnread` returns false for a marked override in `workDir`, so `!pointed` and `heddleRendered` agree. The `!pointed` guard is redundant but harmless.
- **Callers:** the signature of `claudeFileCandidates` is unchanged, and `claudeFileCandidate` still serves the other branches.
- **Test:** the red-check (branch disabled with `false &&`) failed `AutonomousSpecWithSkills` at the delivery assertion and the Verdict assertion. The `if !tt.unmarked` verdict expectation matches the rows, and the final gate was green with 0 failures.

Throwaway repositories created: none.

Further tool calls: none made, because the context already held everything the lens needed.
