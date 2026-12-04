```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record.

**Decisions** (the record has a decision record alone; it has no `Added after Discussion` entries):
- **G1 (Fix):** the farm's missing-program skip check must not count a skip a test provokes on purpose. The fix is one of two options: the check ignores a skip under a passing parent, or the llmkit self-test gives its provoked skip a form the check does not match. The pick must keep the check honest for real missing programs.
- **G2 (Done when):** a full tier2 run on the farm with llmkit in its targets finishes there with no local re-run, and a real skip for a missing program still sends the tier back.

**Changes:**
- **C1** – `internal/testkit/llmkit/llmkit.go:17`: `Claude` takes `testing.TB` instead of `*testing.T`. **Forced by C2:** the self-test can pass in the recorder only through this signature. The call sites I already had in context all pass a `*testing.T`, so none of them changes.
- **C2** – `internal/testkit/llmkit/llmkit_test.go:15-43,58-82`: adds `skipRecorder` and `claudeRecordingSkip`, and the `neither skips` case now asserts the exact skip reason instead of running a skipping inner subtest. **Traces to G1**, second option: no skip event leaves the test, and `gatecli`'s skip check (`internal/gatecli/counters.go` `observeTest`) is untouched, so it stays honest for real missing programs.
- **C3** – `internal/testkit/llmkit/llmkit_test.go:70-81`: renames the loop variable `tc` to `tt` and changes the message form `, want` to `; want`. **Forced by C2:** these lines are inside the loop body C2 rewrites, and the new form follows the repository's Go test convention. It is not separate scope.

**Per decision:**
- **G1:** built by C2, with C1 enabling it.
- **G2:** built by C2 and C1. The only provoked "not on PATH" skip in llmkit, the one in the Goal's trace (`TestClaude/neither_skips/inner`), no longer happens. The skip check is unchanged, so a real `Skipf` from `llmkit.Claude` or another kit still counts as a tool skip.

**Findings:** none. No change lacks a decision, and no decision lacks a change.

**Tool calls:** none; the inherited context held the diff, the decision record, the summary, the commit message and `counters.go`'s skip observer.

**Throwaway repositories created:** none.
