The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/ts-loomcli-families/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/testkit.TestGofmt_ModuleFilesAreFormatted:
internal/testkit/gofmt_test.go:91: internal/loomcli/recordsfamily_beam_test.go:85: not gofmt-formatted; current "// It follows the account set above it.", formatted "\t// It follows the account set above it."; run "lym loom fmt internal/loomcli/recordsfamily_beam_test.go" to rewrite the file to ...

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
