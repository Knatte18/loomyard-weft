The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-board-creel-slack/.lym/verify/verify-12.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain:
cmd/lym/testonlycode_linux_test.go:130: /srv/lf/npek/tree/internal/boardengine/holdwrite.go:93:6: internal/boardengine.judgeHoldWrite is reached by no main package of the module -- a function only tests call lives in a _test.go file or a test-support package, never a production file (see `PATTER...

gate test: failed runs: guard tier1 (exit 1); the exit code is guard tier1's
