```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set, the edits to `_lym/landing/summary.md` for F1 and F2.

Finding sets left unchecked: none.

no findings

The F1 and F2 claims (pooled figures, hold lengths, "a minute sooner") have no stale twin in `internal`, `docs`, `pattern`, `_lym/landing` or `_lym/loom`. The commit message is the one remaining copy, and the review rules it out because it cannot be amended.

Tool calls:
- One grep for the hold figures and "minute sooner" wording across those directories. My context held only the files the fixer read, not the other places that might repeat the claims.
