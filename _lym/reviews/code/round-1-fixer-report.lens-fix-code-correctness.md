```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (lens `fix-code-correctness`).

no findings

- **Change set:** one test rename (`internal/tendercli/cli_test.go:213`), the doc comment of `sweepUserTemp`, the header of `cleanup_integration_test.go`, and a bullet and test name in `_lym/landing/summary.md`. No function body, branch or signature changed, and no test was added.
- **Rename:** the parent's search found the old name only in the past measurement reports under `docs/research/speed/` and in `summary.md`, which now carries the new name. The tier 1 run over both packages passed 72 of 72.
- **Comments:** `sweepUserTemp` resolves the user's temp root, returns the error if that fails, and otherwise returns `root.Sweep(apply)`, which matches the new wording. Both tests in the integration file run `commandSweepingTemp(sweepNoTemp)`, which matches the new header.

I made no further tool calls and created no throwaway repository.
