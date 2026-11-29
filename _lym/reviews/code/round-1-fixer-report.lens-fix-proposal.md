```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out as proposed (F1, F4, F5, F6, F7's fallback, F8, F9).

**LOW** — `internal/fabricengine/doc.go`, the sentence added for F7
The new sentence contradicts the one before it.
- The earlier text still says each kept answer "is a function of the commits its refs name, so it is given again ... while those refs stay where they were".
- The added line says a reading's machine also depends on the fabric config.
- The `keptCodeTips` comment was narrowed to "tip, time and missing verdict", but this package-doc twin was not: its "Each is a function of the commits" still covers the machine.

I built no breaking case for the other proposals:
- **F1 and F8:** each new row depends on the comparison or branch it pins, and the tier-1 run showed the rows passing.
- **F4:** the limit-1 first-parent walk stops before it loads A, and the copied repository leaves the shared fixture untouched.
- **F5:** the answer is now kept under the commit the walk started from. `gitrepo.HeadContains` still returns false for an unborn HEAD. It now reads HEAD before looking up the target, and I found no caller or test that depends on the old order. The grep found no pinned list of verbs or doc that needs `CommitContains`.
- **F6 and F9:** both statements match the code.

Tool calls:
1. A grep of `cmd/lym/gitrepoboundary_test.go`, `internal/gitrepo/doc.go`, `parity_test.go` and the markdown files for `HeadContains` and any pinned list of exported methods. My context had not shown those files.
