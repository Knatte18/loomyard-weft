These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/agents-never-write-autorun-files/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestTmuxIsolation_EveryTestPackageRunsThroughTmuxkitMain:
cmd/lym/tmuxisolation_test.go:274: `PATTERN-test-isolation` violated:
internal/autorunfiles: no TestMain compiles under tags [] on linux, windows, darwin
internal/autorunfiles: no TestMain compiles under tags [tier0,tier1,tier2,tier3] on linux, windows, darwin
internal/autorunfiles: no TestMain compiles under tags [tier0] on linux, windows, darwin
internal/autorunfiles: no TestMain compiles under tags [tier1] on linux, windows, darwin
internal/autorunfiles: no TestMain compiles under tags [tier2] on linux, windows, darwin
internal/autorunfiles: no TestMain compiles under tags [tier3] on linux, windows, darwin
add a TestMain calling os.Exit(tmuxkit.Main(m)) that compiles under every tag set the package's tests compile under

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
