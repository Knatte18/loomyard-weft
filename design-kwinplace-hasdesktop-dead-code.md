# Remove or call kwinplace Snapshot.hasDesktop

`kwinplace-hasdesktop-dead-code` · Task · enhancement, termwindow · running · Friction-Reflect

The upkeep test `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (cmd/lym/testonlycode_linux_test.go) names `internal/kwinplace.Snapshot.hasDesktop` (internal/kwinplace/snapshot.go:78:19) as reached by no main package of the module.

Remove the function together with the tests that test only it, or move it into a _test.go file, or give it its first production caller.
