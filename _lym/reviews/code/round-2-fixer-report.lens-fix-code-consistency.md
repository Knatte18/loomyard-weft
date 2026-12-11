```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1 change set for consistency with nearby code and docs, and re-run the finding's search to see that it covers every site carrying the clause.

Unchecked findings: none. F1 was the only finding, and I re-ran its search.

- **LOW, `docs/tenter-network.md:125`, which the fix did not change but now sits next to its new paragraph at lines 151-154:** the old line now reads as an absolute claim that the new paragraph contradicts.
  - Line 125 says "The block allows no `git-receive-pack` and no `POST`, `PATCH`, `PUT` or `DELETE` on the REST API."
  - The new paragraph says the REST calls of `lym beam pr`, `lym beam ready`, `lym beam pr close` and pair teardown "do not go through the `github-api` route" and "are not refused inside a tent". So REST writes do reach GitHub from inside a tent.
  - A reader of line 125 would conclude that no REST write passes. It should be limited to the `github-api` route, for example "The `github-api` route allows no …", so it agrees with lines 121 and 124 as the fix narrowed them.

Sites covered: the case-insensitive search for "no github write", "makes no github", "writes none", "allow no github" and "github write" across `.go`, `.md`, `.yaml`, `.tmpl` and `.txt` files finds no remaining tent clause.
- The `writes none` hits elsewhere are unrelated, and `prreview/record.go:81` is about a GitHub call, not a write.
- The only "GitHub write" left is the rewritten `tentedCloseRefusal` at `internal/boardcli/intake.go:239`. It keeps the prefix that `intake_test.go:633` asserts.
- The search also covers the twin at `intake_test.go:618`, which the review did not list and the fixer fixed.
- The selfreport test row (`cli_test.go:390`) still matches "file the report as a board note".
- The route names `github` and `github-api` that the new paragraph cites exist on the page at lines 73 and 137.

I created no throwaway repositories.

Tool calls:
1. A repo-wide grep for every phrasing of the clause, to re-run the finding's set search over files my context had not covered.
2. A grep for route names on the doc page and for tent-plus-GitHub wording in other markdown, to check that the route names the new paragraph cites exist and that no other doc repeats the clause.
