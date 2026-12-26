These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/dev-build-spares-other-hubs/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/internal/pattern.TestOverview_RealFilePassesCheck:
internal/pattern/overview_test.go:34: oversize-background pattern/PATTERN-config-layers.md (line 0): pattern/PATTERN-config-layers.md is 10338 bytes, 98 over the 10240 cap; way forward: keep the rule, its reason, its exceptions, its bounds and what enforces it, and move how the code works to the...

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
