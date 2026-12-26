```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F3 change set against its siblings, docs, tests and cross-references.

Findings whose set I left unchecked: none.

no findings

Calls made:
- grep over `docs`, `internal` and `lymnet` (not `docs/research`) for other statements of the option and one-invocation rule (F1, F2). My context held only the sites the review named and the `all_targets` hits.
- grep for the farm and `results: trx` advice, plus `docs/gate-farm.md` around line 1071 (F3). My context lacked that doc's text and any other statement of the advice.

No throwaway repository was created.
