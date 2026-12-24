These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-starts-own-server/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCheckedCallInvariant_RawSitesMarkedAndPinned:
cmd/lym/checkedcall_test.go:112: `PATTERN-gitrepo-client-boundary` violated: unmarked raw call site(s):
lymnet/farmserve/peerservice.go:131: contains raw token "r.run(" with no adjacent //gitexec:raw marker (same line or the line immediately above) — mark it with the justification if the raw form is correct here, or migrate the call to the checked entry point

github.com/Knatte18/loomyard/cmd/lym.TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor/declared_files_hold_no_unannounced_sub-second_wake:
cmd/lym/daemonwakeups_test.go:253: declared unbounded-wait file internal/gatecli/pair.go is unreadable: open /srv/lf/gbup/tree/internal/gatecli/pair.go: no such file or directory; fix the list in cmd/lym/daemonwakeups_test.go
cmd/lym/daemonwakeups_test.go:261: `PATTERN-daemon-wakeups` violated: lymnet/farmserve/entry.go:30:20: sub-second duration 200 * time.Millisecond; raise it to a second or more, or annotate the line with `//lym:one-shot <reason>`
cmd/lym/daemonwakeups_test.go:253: declared unbounded-wait file lymnet/farmlisten/deploy.go is unreadable: open /srv/lf/gbup/tree/lymnet/farmlisten/deploy.go: no such file or directory; fix the list in cmd/lym/daemonwakeups_test.go

github.com/Knatte18/loomyard/cmd/lym.TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain:
cmd/lym/testonlycode_linux_test.go:130: /srv/lf/isq5/tree/lymnet/lymrelease/install.go:75:6: lymnet/lymrelease.CheckParts is reached by no main package of the module -- a function only tests call lives in a _test.go file or a test-support package, never a production file (see `PATTERN-test-only-...

gate test: failed runs: guard tier0 (exit 1), guard tier1 (exit 1); the exit code is guard tier0's
