These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/boardengine-git-calls-rest/.lym/verify/verify-3.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCheckedCallInvariant_RawSitesMarkedAndPinned:
cmd/lym/checkedcall_test.go:116: `PATTERN-gitrepo-client-boundary` violated: per-package raw-site count drifted from the pinned map:
internal/gitrepo: found 6 raw site(s), pinned at 5 — if this is a new, deliberate raw site, add its //gitexec:raw marker and add or update this package's entry in checkedCallPinnedRawSites

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
