```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff to the decision record's `## Goal` (a decision record alone is the answer key).

**Per change**
- C1, `internal/patternlint/doc.go:19`: the `Bound:` sentence saying a task that merges its parent branch's own parent must cut the combined growth past its limit itself. Traces to G2.
- C2, `internal/patternlint/doc.go:20`: the sentence giving the cause, that the base lies on the parent branch and lacks the merged commit, so the merge raises no limit. Traces to G2. It explains the same bound, and its content is the Goal's own statement of the cause, so it is not separate scope.

The range holds one commit (2c431711e), one file and two added lines. No other change exists.

**Per decision**
- G1, tell `Lint` and `BaseAt` the tip of the beam's parent branch too: built by none. The Goal says "Choose one", and the diff takes the other option, so this is no gap.
- G2, keep the behaviour and add a `Bound:` sentence under `# Merges of the parent` in `internal/patternlint/doc.go`: built by C1 and C2. The placement is right (heading at line 11, the new lines follow the existing `Bound:` at line 18). `lint.go` is untouched in the range, so the behaviour is kept.
- `Added after Discussion` entries: the record has none.
- `## Rulings`: the record has none. The arbiter's ruling quoted in the Goal accepts the gap for the earlier run and agrees with G2.

**Findings**
None.

**Tool calls**
None made; the inherited context held everything the procedure needed.
