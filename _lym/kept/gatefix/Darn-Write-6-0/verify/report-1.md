The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/git-lookups-in-process/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestGitrepoBoundary_PinnedRunCallSites:
cmd/lym/gitrepoboundary_test.go:216: `PATTERN-gitrepo-client-boundary` violated: runner-calling method set drifted from the pinned list:
pinned but no longer r.run-bound: resolvePushDestination

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
