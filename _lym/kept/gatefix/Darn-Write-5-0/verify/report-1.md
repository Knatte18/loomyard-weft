The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/config-set-empty-string-quotes/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/testkit.TestGofmt_ModuleFilesAreFormatted:
internal/testkit/gofmt_test.go:91: internal/configcli/doc.go:54: not gofmt-formatted; current "// A value of `\"\"` or `''` is the empty string, the same as `key=`.", formatted "// A value of `\"\"` or `”` is the empty string, the same as `key=`."; run "lym loom fmt internal/configcli/doc.go" ...

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
