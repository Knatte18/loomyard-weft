```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1 change (the `Fatalf` text in `scenarios_test.go:157`) through the fix-code-correctness lens.

Findings: no findings.

- **Changed text:** only the string literal of one `t.Fatalf` changed, in the `session-ends` scenario. The format verbs and arguments are unchanged: `%d` takes `paneEndPolls` and `%+v` takes `last`. Vet passes (`go vet ./internal/testkit/tmuxrec` was clean), so the format string and arguments agree.
- **Callers:** no signature or behaviour changed. The message is reached only when `ended` is false after `paneEndPolls` reads. The wording now matches the loop condition at line 150, which needs both the listing and the status to read the strand dead.
- **Test added or changed:** none. No assertion moved, so no red-check applies.

Tool calls made: none. My context already held the changed file and the vet result.
