These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/deploy-race-two-landings/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestHermeticGitEnv_GitSpawningPackagesHaveTestMain:
cmd/lym/hermeticenv_test.go:159: `PATTERN-test-isolation` violated:
tools/deploy: contains git-spawning token "exec.Command" (in tools/deploy/releasesource_test.go) but no test file in the package contains HermeticGitEnv — add a testmain_test.go calling gitkit.HermeticGitEnv(), or add an allowedNonHermetic entry in cmd/lym/hermeticenv_test.go with a reason

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
