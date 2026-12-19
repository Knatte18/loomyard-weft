These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-gate-remaining-calls/.lym/verify/verify-5.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet:
cmd/lym/filelength_test.go:118: `PATTERN-file-length` violated:
internal/battencli/arm.go: 1110 lines, past its ratchet entry of 1107; cut it to 1107 lines or fewer, or split the file
internal/battencli/wire.go: 1689 lines, under its ratchet entry of 1691; lower the entry to 1689
internal/loomcli/landingdeps.go: 1062 lines, past its ratchet entry of 1061; cut it to 1061 lines or fewer, or split the file

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
