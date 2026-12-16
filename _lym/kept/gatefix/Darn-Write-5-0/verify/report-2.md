These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/pattern-at-anchor/.lym/verify/verify-6.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet:
cmd/lym/filelength_test.go:114: `PATTERN-file-length` violated:
internal/landingshed/finalize.go: 1616 lines, past its ratchet entry of 1615; cut it to 1615 lines or fewer, or split the file
internal/loomcli/landingdeps.go: 1255 lines, past its ratchet entry of 1254; cut it to 1254 lines or fewer, or split the file
internal/loomcli/wiring.go: 1662 lines, past its ratchet entry of 1661; cut it to 1661 lines or fewer, or split the file
internal/pairteardown/teardown.go: 1004 lines, past the 1000-line cap; split the file
internal/shedadapters/bouncer.go: 2383 lines, past its ratchet entry of 2381; cut it to 2381 lines or fewer, or split the file

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
