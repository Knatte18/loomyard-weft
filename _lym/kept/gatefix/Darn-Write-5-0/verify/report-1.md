The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tented-token-expiry-restart/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/shuttleengine.TestWait_UsageLimitSwitchRelaunchesInTheRun/ASessionThatFailsItsLoginAgainBeforeEndingATurnAsksTheRenewalForANewToken:
internal/shuttleengine/accountrelaunch_test.go:592: Wait() = outcome "timeout", error <nil>; want done

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
