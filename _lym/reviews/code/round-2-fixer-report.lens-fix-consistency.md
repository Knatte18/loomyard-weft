```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's change set (`doc.go`, `runlog.go`, the landing summary).

no findings

- The two behaviours cut from `internal/gatecli/doc.go` (a grant that beats a move, and a farm lost during the wait) are still documented at `internal/gatecli/farmchoice.go:76-77`.
- The new doc sentence and the added summary sentence on stderr agree with each other.
- The summary's timeout bullet matches `helperUnitEnv + "=3s"` (`internal/gatecli/test_integration_test.go:2086`) and the `Loosened-Check` trailer.
- The summary's Tests section matches the tests as read.

Tool calls:
- One Bash call: grepped the sibling "weighing" statements, the timeout value at the test site and other copies of the changed phrases, because the context lacked a repository-wide search for them.
