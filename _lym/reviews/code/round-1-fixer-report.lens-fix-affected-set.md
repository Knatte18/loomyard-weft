```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F1: `readSlugFixers` has one caller (`internal/gatecli/report.go:103`), now guarded by `len(slugs) > 0`. There are no other sites.
- F2: the callers of `readKeptFixers` are `ComputeFixers` (`internal/reportengine/fixers.go:104`) and `ComputeSlugFixers` (`internal/reportengine/fixers.go:159`). These are the two reports named, `lym report fixers` and `lym gate report`, and `reports` covers both.
- F3: the only other doc site that names `ComputeSlugFixers` is `internal/reportengine/fixers.go:3`, whose file header already says it serves per-slug tallies. It needs no change.

Tool calls (1):
1. One grep for `readSlugFixers`, `ComputeSlugFixers` and `readKeptFixers` callers, plus the blast-radius lines. My context lacked a repo-wide caller search.

No throwaway repositories created.
