These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-throttle-switch/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:415: lym gate farm throttle: non-invocable group carries audience "operator"
cmd/lym/clitree_test.go:415: lym gate farm throttle off: Use token "[<farm" is not <arg>, [<arg>], <arg>..., [<arg>...], --flag <value> or a {...} span; Use token "machine>]" is not <arg>, [<arg>], <arg>..., [<arg>...], --flag <value> or a {...} span
cmd/lym/clitree_test.go:415: lym gate farm throttle on: Use token "[<farm" is not <arg>, [<arg>], <arg>..., [<arg>...], --flag <value> or a {...} span; Use token "machine>]" is not <arg>, [<arg>], <arg>..., [<arg>...], --flag <value> or a {...} span

github.com/Knatte18/loomyard/cmd/lym.TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor/tickers_stay_in_declared_files:
cmd/lym/daemonwakeups_test.go:264: `PATTERN-daemon-wakeups` violated:
/home/knatte/Code/loomyard-LYMHUB/farm-throttle-switch/internal/gatecli/farmthrottle.go:228:12: time.NewTicker or time.Tick outside the declared unbounded-wait files; list the loop in unboundedWaitFiles in cmd/lym/daemonwakeups_test.go, or explain it there, in the same commit

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
