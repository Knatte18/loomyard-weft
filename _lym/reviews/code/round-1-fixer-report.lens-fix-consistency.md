```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-round change set against its surroundings for stale twins (lens fix-consistency).

**Findings**

1. LOW, `internal/loomshed/verifygate.go:300`, the `notebookLintFindings` header.
   - It says the notebooks "still hold outputs or are not a notebook's JSON".
   - The F2 fix adds a third finding class: an nbformat below 4 comes back as a `Finding` from `parseNotebook`. The F4 `WayForward` text already says "or as an old nbformat".
   - The header and the way forward now disagree on what a finding can be.

2. LOW, `internal/loomcli/stripnotebooks.go`, the Long help (lines 30-32).
   - It says only "A changed notebook that is not a notebook's JSON fails the call before any notebook is rewritten."
   - F2 makes `stripOutputs` fail the same way for an nbformat 3 notebook, so the help understates the refusal.
   - `internal/notebooklint/changed.go`'s `StripChanged` doc comment ("A notebook that is no notebook's JSON fails the call…") and `_lym/landing/summary.md` line 15 have the same gap.

3. LOW, `internal/notebooklint/doc.go`, lines 5-8.
   - It says the lint "reports each one that still holds outputs at HEAD" and never mentions the not-JSON or old-nbformat findings.
   - It also omits that HEAD is now read with the repository's filters applied (F1). The `LintCommitRange` doc comment was updated, but the package doc was not.
   - `_lym/landing/summary.md` line 10 ("reads HEAD") is likewise unchanged, though this is minor.

4. LOW, `internal/notebooklint/changed.go`, `WayForward` (line ~47).
   - The sentence now holds two "then" clauses, and the caller `verifygate.go:305` appends "then re-step the row".
   - The result reads: "…first repair…; then clear the outputs with `…`, which clears…, then commit the cleared notebooks, then re-step the row."
   - It is readable but clumsy.
   - This is a style point only.

5. LOW, `_lym/landing/summary.md`, the Tests section (line 45).
   - It lists the tier0 rows and the tier1 walk, but not the new nbformat 3 row or the renamed `work/zbroken.ipynb` ordering.
   - The Tests section is a description, not an assertion, so this is a minor staleness only.

No test or code contradiction found for the F1, F3, F5, F6, F7 and F8 changes.

**Tool calls (1 of 6)**
- Read `internal/loomshed/verifygate.go` lines 290-310, to see the caller of `WayForward` and the lint header text. My context held only `changed.go`.
- Also ran a grep over the repo for `notebooklint`, `strip-notebooks` and `WayForward` references, plus `cat` of `internal/notebooklint/doc.go`, because my context lacked the package doc and the other consumers.

No throwaway repositories created.
