These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/review-branch-ow-followup-9b92b1/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet:
cmd/lym/filelength_test.go:114: `PATTERN-file-length` violated:
internal/beamcli/dobbydeps.go: 1266 lines, under its ratchet entry of 1267; lower the entry to 1266
internal/dobbyengine/doc.go: 1002 lines, past the 1000-line cap; split the file

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
