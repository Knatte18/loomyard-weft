These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/entry-type-rule-set/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet:
cmd/lym/filelength_test.go:113: `PATTERN-file-length` violated:
internal/boardcli/cli.go: 1536 lines, past its ratchet entry of 1513; cut it to 1513 lines or fewer, or split the file
internal/boardengine/store.go: 1149 lines, past its ratchet entry of 1148; cut it to 1148 lines or fewer, or split the file

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:415: lym board upsert: Long is 2056 bytes; the cap is 2000, so move the long page into the package doc

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
