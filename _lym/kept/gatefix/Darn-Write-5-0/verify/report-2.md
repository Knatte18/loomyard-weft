These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/arras-drop-parent-align/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet:
cmd/lym/filelength_test.go:114: `PATTERN-file-length` violated:
internal/loomcli/landingdeps.go: 1254 lines, under its ratchet entry of 1294; lower the entry to 1254
internal/loomcli/wiring.go: 1661 lines, under its ratchet entry of 1663; lower the entry to 1661
internal/shedadapters/bouncer.go: 2381 lines, under its ratchet entry of 2398; lower the entry to 2381

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
