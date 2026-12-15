```yaml
lens: fix-code-consistency
outcome: reported
```

No stale siblings: `farmmachine.go:163` ("the one the record keeps", followed by the name-fallback sentence) is already accurate, and `farmmachine.go:106` describes what a pairing writes, which is correct.

Findings: no findings.

Set check (F1/F2 premise: "keeps its SSH destination" phrasing under `internal/farmcore`, `internal/gatecli`, `cmd`): every remaining hit is either unrelated or correct as written.

Calls:
1. grep of `internal/farmcore internal/gatecli internal/farm* cmd` for the "keeps … destination" phrasing, to rerun F1/F2's search across the set. The first, repo-wide grep was too broad and its output was truncated.

Throwaway repositories created: none.
