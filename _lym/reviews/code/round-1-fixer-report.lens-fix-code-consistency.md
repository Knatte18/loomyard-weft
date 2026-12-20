```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the change set for F1–F3.

Unchecked sets: none.

no findings

Tool calls:
- grep for the "every source" claim in `internal/hubgeom`, `_lym/landing` and `docs`, plus `git log -3` messages: my context did not show other occurrences or the commit bodies.
- grep for the pair-add counts in the same places: my context showed only `_lym/landing/summary.md`.
- grep for "freshly added"-style wording in `internal/hubgeom`: my context showed only spans of the geometry test.
