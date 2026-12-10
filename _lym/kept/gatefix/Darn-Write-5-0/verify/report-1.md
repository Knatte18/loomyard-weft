The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/root-driven-beam/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/testkit.TestGofmt_ModuleFilesAreFormatted:
internal/testkit/gofmt_test.go:91: internal/boardengine/ownerplan_test.go:120: not gofmt-formatted; current "\t\twantPrime  string", formatted "\t\twantPrime      string"; run "lym loom fmt internal/boardengine/ownerplan_test.go" to rewrite the file to its formatted form

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
