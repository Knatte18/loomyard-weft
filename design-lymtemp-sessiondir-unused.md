# Remove lymtemp.SessionDir or give it a caller

`lymtemp-sessiondir-unused` · Note · enhancement, cwd

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`) reports that no main package reaches
`internal/lymtemp.SessionDir` (`internal/lymtemp/session.go`).
Its last callers went with `6c65d596b` and `50a312b15`, the removals of tenter from `lym machine` and from code runs.

Remove it with the tests that test only it, or give it its first caller.
`session.go` also holds the sweep's handling of session directories and owner files, which may still have to clear directories already on disk; check that before cutting more than the function.
