```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F15 change (`internal/viewcli/hubs_test.go`, `seedHaltedRun`).

Sets left unchecked: none.

no findings

- F15's set, which is hand-written module config in tests this branch changed, has no other member among the added lines my search matched.
- `internal/hubview/server_test.go:105-111` hand-writes a `viewconfig` file. The branch diff did not add those lines, so it is outside this change.
- The `seedHaltedRun` doc comment, which says the level is halts, still agrees with the code.

Tool calls (1 of 6): one Bash call that searched the added lines of the branch's test diff, and `internal/viewcli` and `internal/hubview`, for config writes. My context held only `hubs_test.go`, not the other test files.
