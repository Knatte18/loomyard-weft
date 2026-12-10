```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (the F1 test loop), using the fix-code-correctness lens.

No findings.

- **F1 loop** (`internal/heddleengine/overview_test.go`, the order check):
  - Each name builds the heading "\n## `&lt;name&gt;`\n" and looks it up in `texts[OverviewFileName]`, with `last` starting at 0.
  - If a heading is missing, `strings.Index` returns -1, so `-1 &lt;= 0` reports an error. A dropped view is caught.
  - If two views are swapped, the later name's index is at or below `last`, which also reports an error. The fixer's red-check showed this: with the `BoardPolicyFileName` and `ClaudeSettingsFileName` rows swapped, the test failed at `overview_test.go:151`.
  - `OrchPromptFileName` is on the list even though no `ORCH.md` is written without a role reader. The index still renders its section, and the unbroken run passed, so the literal list matches what the code produces.
- **Signatures:** none changed, so no caller is affected.
- **F2 and F3:** both change prose only. The new text matches `orchPromptIntro` (`orchprompt.go:16-26`, which names `SESSION-PROMPTS.md` and not `HEDDLE.md`) and `targetView.render`'s doc comment (`targetviews.go:109`, which leaves out the operator layer).

I created no throwaway repositories and made no further tool calls.
