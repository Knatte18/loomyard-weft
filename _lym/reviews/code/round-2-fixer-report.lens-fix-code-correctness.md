```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness).

no findings

Calls:
- `gofmt -d` on `farmroute_integration_linux_test.go` and `git status --short`: my context did not show the formatting after the last edits, or that the red-check breaks were gone. Both printed nothing.

No throwaway repository created.
