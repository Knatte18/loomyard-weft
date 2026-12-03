```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, through the fix-affected-set lens, that the fix covers every member of each set-shaped finding.

Findings left unchecked: none.

no findings

- **F1** (claims that a front-loaded window cannot reach its limit early): the stale "without reaching it" and "costs at most sessions that wait" wording is gone from `docs/` and `internal/`. That includes the `pacing.go` and `template.yaml` twins the review did not name. `claudeengine/doc.go:138` says only "The target sits close to the limit." and makes no such claim.
- **F3** (claims that the seven-day forecast orders accounts): the remaining "forecast that orders an auto pick" lines (`config.go:51`, `pacing.go:31`, `template.yaml:22`) describe the pacing block as a whole, not the seven-day forecast. The fix did not touch or reach them.
- **F2** (the scale claim in the change description): its premise is a single bullet, not a set. The fixer's earlier search for `fivefold` showed no twin outside the excluded record directories.

Tool calls (3 of 6), no throwaway repositories created:
1. `git grep` for early-spend and limit-reaching wording in `docs`, `internal` and markdown, because my context's search used a narrower pattern.
2. `git grep` for seven-day or forecast "orders/ranks" wording in `docs` and `internal`, because F3's set had not been searched beyond "orders accounts".
3. `git grep` of the pacing paragraph and week mentions in `claudeengine/doc.go`, because that file was not in my context.
