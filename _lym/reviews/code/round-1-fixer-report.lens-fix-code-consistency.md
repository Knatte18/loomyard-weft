```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F3 fix change set against its surroundings.

**Sets left unchecked:** none. I reran the searches for F1, F2 and F3.

no findings

- **F1:** `LagLine` is wired only in `internal/beamcli/dobbyprime.go`, and its contract still holds. The old `AFailedLagReadPostsNothing` name and the old "A failed read posts nothing" wording did not turn up in the narrowed search. `_lym/landing/summary.md` agrees with the new behaviour.
- **F2:** no "set of keys" promise about the lag line remains in `internal`, `docs`, `cmd` or `_lym/landing`. `docs/research/README.md:424` mentions the notice without saying how often it posts.
- **F3:** the `tenterBudgetLine` doc now agrees with its format string and the expected lines in `tenterbudget_test.go`.

Tool calls:
1. Searched for the lag-once wording: my context held only the fixer's search of Go files, not of `docs` or `_lym/landing`.
2. Searched broadly for failed-read and `LagLine` sites: my context lacked a repository-wide view of docs that describe the failure. The output was too large to use whole.
3. Searched for budget line descriptions: my context showed only the function, not other docs or tests that describe the line.
4. Repeated the second search with narrower terms and paths, for the same reason.
