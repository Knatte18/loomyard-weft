# Remove or call hubevents.WebLogFilePath: no main reaches it

`web-log-file-path-dead` · Task · bug, logger · starting · Worktree-Create

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (cmd/lym/testonlycode_linux_test.go:98) names dead code:

`internal/hubevents/event.go:126:6: internal/hubevents.WebLogFilePath is reached by no main package of the module`

Only tests call it (internal/hubevents/hubevents_test.go, internal/shuttlecli/hookweb_test.go).
It came with `area-web-hook-log` (fefb80ffb).
Remove the function with the tests that test only it, move it into a _test.go file, or give it its first production caller.