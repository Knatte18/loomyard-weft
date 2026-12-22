These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/revert-landing-fabric-cut/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain:
cmd/lym/testonlycode_linux_test.go:131: /home/knatte/Code/loomyard-LYMHUB/revert-landing-fabric-cut/internal/lymtemp/session.go:38:6: internal/lymtemp.SessionDir is reached by no main package of the module -- a function only tests call lives in a _test.go file or a test-support package, never a ...
cmd/lym/testonlycode_linux_test.go:131: /home/knatte/Code/loomyard-LYMHUB/revert-landing-fabric-cut/internal/lymtemp/session.go:59:6: internal/lymtemp.writeSessionOwner is reached by no main package of the module -- a function only tests call lives in a _test.go file or a test-support package, n...

gate test: failed runs: guard tier1 (exit 1); the exit code is guard tier1's
