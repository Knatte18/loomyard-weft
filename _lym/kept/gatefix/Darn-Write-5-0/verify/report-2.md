These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/action-entry-kind/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet:
cmd/lym/filelength_test.go:116: `PATTERN-file-length` violated:
internal/boardcli/cli.go: 1441 lines, under its ratchet entry of 1442; lower the entry to 1441
internal/boardengine/render.go: 1044 lines, under its ratchet entry of 1053; lower the entry to 1044
internal/boardengine/store.go: 1135 lines, under its ratchet entry of 1148; lower the entry to 1135

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
