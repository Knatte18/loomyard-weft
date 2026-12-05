```yaml
lens: fix-affected-set
outcome: reported
```

Findings (lens fix-affected-set):

**LOW** — `internal/shedrecipe/recipe.go:120`, the `Env.VerifyMergeBase` field comment, was not updated for F5.
- The comment reads "It is the base of the headroom lint, or of both lints when VerifyTreeScope is set; nil skips the headroom lint."
- That is the same stale claim F5 fixed at `shed-recipe-spec.md:166` and `entries_gate.go:56-57`. The notebook lint now also runs from this base, and a nil merge base skips the notebook lint too.
- This is the doc comment on the field itself, which the verify gate reads. It is a twin of the two sites the fix changed.
- Evidence: the grep for `both lints|VerifyMergeBase.*headroom` found it. `internal/loomshed/verifygate.go:67-73,162` shows the notebook lint runs from the same `mergeBase`.

Checked, no findings:
- **F5 other sites:** `shed-recipe-spec.md:166`, `entries_gate.go:56-57`, `loomshed/doc.go:61` and `verifygate.go:67-73` all agree. `entries_gate.go:176` speaks of the PATTERN.md base only, so it is not stale.
- **F1:** the only production caller of `notebooklint.LintCommitRange` is `verifygate.go:162`. `LintCommitRange` is the only place that reads a notebook at a revision, so `FilteredFileAt` covers the set.
- **F4:** the sole caller of `WayForward` is `notebookLintFindings` at `verifygate.go:305`, so the changed text reaches every site.

Left unchecked: F2's wider set of nbformat readers, and the tests that assert `WayForward` wording. That is outside what I read in my call budget.

Tool calls:
1. grep for `both lints` and the `VerifyMergeBase` wording across Go and markdown, to rerun F5's set; my context held only the two sites the review named.
2. grep for `notebooklint.`, `FileAt(` and `WayForward(` call sites, for the F1 and F4 sets; my context lacked the callers of the changed functions.
3. Read `recipe.go:114-123`, to confirm the stale comment in context.
4. grep for `headroom` near merge-base wording, a second sweep for F5 twins.

No throwaway repositories created.
