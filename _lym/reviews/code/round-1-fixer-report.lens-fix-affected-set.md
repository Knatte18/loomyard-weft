```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

The review's set was the wording assertions in the Describe clean-gate test. The search shows the only copies left are in `internal/loomshed/cleangate_integration_test.go`. That file belongs to the undo gate's own test and is where those checks should live. The other `shedrecipe` hit is the one remaining check at lines 54-58, "Never commit" present and "Commit each one" absent, which is the check that separates the undo gate from the plain gate.

I made one tool call: a grep over `internal/**/*_test.go` for the three phrases. My context had no view of other tests that might repeat the wording.

I created no throwaway repositories.
