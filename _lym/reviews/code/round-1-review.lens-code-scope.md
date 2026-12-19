```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the goal points of the decision record.

**Per change**
- **C1:** `internal/shuttleengine/claudeengine/session.go:400-417`. The const `apiErrorRetryPrompt` becomes the var `apiErrorRetryPrompts`, holding both wordings, and `holdsOnlyAPIErrorPrompt` now matches with `slices.Contains`. This traces to G1 (recognise both wordings) and builds the mechanism for G3. The doc comment edits ("one of apiErrorRetryPrompts", "so a prompt wrapped") are forced by C1.
- **C2:** `session_test.go:66-70`. This is a new `TestIdleSession` row with the newer wording, and it traces to G2 (a test of each wording).
- **C3:** `session_test.go:247`. This is a new `TestInputBoxText` row with the newer wording, and it traces to G2.

**Per goal point** (the record has no `Added after Discussion` entries)
- **G1, recognise both wordings as Claude Code's own retry prompt:** built by C1. Both literals are in `session.go:404-405`.
- **G2, a test of each:** built by C2 and C3 for the newer wording. The older wording's rows were already there at the base (`session_test.go:63`, `:246`, and the wrapped row at `:248`).
- **G3, a revive clears and resends after an API error with no one at the pane:** built by C1. Both callers of the matcher get the newer wording: `IdleSession` (`session.go:109`) and `InputBoxText` (`session.go:135`). `judgeReadiness` reads the box text from `InputBoxText` (`readiness.go:116`, `:163-165`), so the "holds a draft" refusal no longer fires. Nothing outside the matcher had to change.

**Findings:** none. Every hunk traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Tool calls: none; the context I inherited already held everything this lens needed.
