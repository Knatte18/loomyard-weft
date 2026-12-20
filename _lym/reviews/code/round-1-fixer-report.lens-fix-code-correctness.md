```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

no findings

Commit b53827921 changes only two doc comments in `internal/shedcli/parity_test.go`, above `seedRunForTest` and `TestParity_Scenario`. It changes no function, branch or signature and adds no test, so there is no input to trace, caller to check or test to prove.

Tool calls: none. No throwaway repositories created.
