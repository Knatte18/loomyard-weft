```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the decision record's `## Goal` points.

**Decisions** (the record holds no `Added after Discussion` entries):
- G1: Settings lym writes for its Claude sessions deny the Agent tool's `isolation: "worktree"`.
- G2: The dobby's orphan scan skips worktrees under `.claude/worktrees/`.
- G3: `docs/` states both rules.
- The decision's constraint: the fix stays out of fabric. No hunk touches `fabricengine`, `fabriccore`, `fabriclayout` or `fabriccli`, and the prime's exclude is left alone.

**Per change → decision:**
- C1 `internal/shuttleengine/claudeengine/settings.go`: adds `steerAgentWorktreeDeny`, `agentWorktreeIsolationPattern` and the `Agent` row in `claudeDenies`, installed always, and rewrites the file header. → G1
- C2 `internal/shuttleengine/claudeengine/manifest.go`: adds `agentWorktreeDenyKey` and the engine-keyed guard candidate, with its `manifest_test.go` row. → forced by C1, since every installed deny gets a manifest guard item.
- C3 `pattern/PATTERN-engine-parity.md`: a bullet on the engine-keyed `agent-worktree-deny` item. → forced by C2, the rule document it would otherwise leave incomplete.
- C4 `internal/shuttleengine/claudeengine/config.go`: retired-key comment and way-forward now say "as a whole". → forced by C1, since "no run denies the Agent tool" became false.
- C5 `internal/shuttleengine/claudeengine/doc.go`: the Agent-row paragraph. → forced by C1, and part of G3.
- C6 `settings_test.go` (count 10→11, renamed Agent-entry test), `testdata/settings-golden.json` (only the added Agent entry, per the word-diff) and `hookcmd_integration_test.go` (new hook test). → forced by C1.
- C7 `internal/battencli/leftoverpairs.go`: `claudeAgentWorktreesDir`, `madeForClaudeSubagent` and the skip in `dobbyOrphans`, plus a doc line, with the `leftoverpairs_integration_test.go` worktree. → G2
- C8 `internal/dobbyengine/doc.go`: the orphan-pair line. → forced by C7, and part of G3.
- C9 `docs/overview.md:753-756`: states the deny and the scan skip. → G3
- C10 commit 314190989 rewraps comments. → forced by the comment lint on C1–C8.

**Per decision → changes:**
- G1: C1, plus forced C2–C6.
- G2: C7, plus forced C8.
- G3: C9, with C5 and C8.
- No decision is left unbuilt, and no change is unrequested.

**Findings:** none.

Tool calls: none. The inherited context held the decision record, the commit log and every diff piece.
Throwaway repositories created: none.
