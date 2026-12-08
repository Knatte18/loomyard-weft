```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (lens: fix-code-correctness).

No findings.

The fix changed one file, `_lym/landing/summary.md`, under Design decisions in the **Access by name only.** bullet. It changed no Go function, branch, signature or test. That leaves nothing to trace step by step and no callers to check. No test was added, so none needed a red-check. The code the text describes, the creel rule at `internal/areaengine/ruleset.go:70` that grants `write` on `geom.HubCreelDir` as a directory rule, is as my context shows it.

No throwaway repositories created.

No further tool calls made.
