These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/landing-solo-paths-and-outage/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCheckedCallInvariant_RawSitesMarkedAndPinned:
cmd/lym/checkedcall_test.go:112: `PATTERN-gitrepo-client-boundary` violated: unmarked raw call site(s):
internal/landingshed/finalize.go:1221: contains raw token "r.run(" with no adjacent //gitexec:raw marker (same line or the line immediately above) — mark it with the justification if the raw form is correct here, or migrate the call to the checked entry point

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
