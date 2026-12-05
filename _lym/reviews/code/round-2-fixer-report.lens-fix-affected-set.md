```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Searched for every test that drives `moveAccountCmd`. There are two. The tier-1 integration test at `moveaccount_integration_test.go:71` runs without `--on-failed-check`, so it covers the relaunch with the default `always` mapping. The fixed table test at `accountrenew_test.go:188` covers `--on-failed-check`, both the refusal path and the relaunch with `always == false`. Between them, both flag mappings and both outcomes (relaunch, refusal) are covered. The one unpinned site is the `wireCLI` closure that passes `os.Getpid()` and `true`, which the review left out of scope.

Tool calls:
1. `grep` for `moveAccountCmd()`, `onFailedCheckFlag` and `afterPIDFlag` across `internal/**/*.go`: my context had no repo-wide caller list.

No throwaway repositories created.
