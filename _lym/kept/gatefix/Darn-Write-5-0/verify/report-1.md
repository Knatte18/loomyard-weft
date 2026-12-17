The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tenting-git-policy-missing/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/shuttleengine.TestRunner_TentingChanged/ASwitchTurnedOnAfterTheLoadIsRead:
internal/shuttleengine/tentingrestart_test.go:99: TentingChanged() = false, shuttle: no session starts inside tenter, since the host runs its commits under the hub's host git policy: fabricengine: find the git data of /tmp/lym-1000/r7ufq/TestRunner_TentingChangedASwitchTurnedOnAfterTheLoadIsRead...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
