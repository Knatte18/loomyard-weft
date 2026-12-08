```yaml
lens: fix-code-correctness
outcome: reported
```

fix-code-correctness: check the code the fix changed, run concrete inputs through it, and check its callers and the tests it added.

no findings

The fix changed no code, signature or test. The only edit is to the third bullet under `## Design decisions` in `_lym/landing/summary.md`, so there is no function to step through, no caller to check and no test to red-check.

That bullet makes three factual claims, and the code supports all of them:
- **The passage exists only when `darn.report_dir` is set:** `internal/darnengine/spec.go:108` says the report passage is added "With cfg.ReportDir set", and `internal/darnengine/config.go:53` says an empty value "asks for no report file".
- **The docs profile sets no `darn.report_dir`:** `internal/runprofile/template.yaml:96-98` gives the docs profile's darn row as `{writer: "sonnet[medium]"}` only.
- **The description still validates:** `lym loom validate-description` returned `ok: true` after the edit.

I created no throwaway repository.

Tool calls:
- A grep for `report_dir` and `ReportDir` under `internal`. My context did not show where the report passage depends on `ReportDir`, and the bullet's "only on a run that sets `darn.report_dir`" claim rests on that.
