These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/peer-carried-farm-runs/.lym/verify/verify-6.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestNetworkModule_EachConcernHasItsOwner/Tree:
cmd/lym/networkowner_test.go:210: stale allowlist entry "lymnet/farmserve/entry.go" matched nothing; remove it

github.com/Knatte18/loomyard/cmd/lym.TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor/declared_files_hold_no_unannounced_sub-second_wake:
cmd/lym/daemonwakeups_test.go:252: declared unbounded-wait file lymnet/farmserve/dial.go is unreadable: open /srv/lf/otcx/tree/lymnet/farmserve/dial.go: no such file or directory; fix the list in cmd/lym/daemonwakeups_test.go
cmd/lym/daemonwakeups_test.go:252: declared unbounded-wait file lymnet/farmlisten/forward.go is unreadable: open /srv/lf/otcx/tree/lymnet/farmlisten/forward.go: no such file or directory; fix the list in cmd/lym/daemonwakeups_test.go
cmd/lym/daemonwakeups_test.go:252: declared unbounded-wait file lymnet/farmserve/handoff.go is unreadable: open /srv/lf/otcx/tree/lymnet/farmserve/handoff.go: no such file or directory; fix the list in cmd/lym/daemonwakeups_test.go
cmd/lym/daemonwakeups_test.go:252: declared unbounded-wait file lymnet/farmserve/link.go is unreadable: open /srv/lf/otcx/tree/lymnet/farmserve/link.go: no such file or directory; fix the list in cmd/lym/daemonwakeups_test.go

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
