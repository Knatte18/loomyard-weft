# Gate fix reply

## Fixed

- `TestWait_UsageLimitSwitchRelaunchesInTheRun/ASessionThatFailsItsLoginAgainBeforeEndingATurnAsksTheRenewalForANewToken` (`internal/shuttleengine/accountrelaunch_test.go`).
  The row set `run.state.Tented` but left the runner's tenting switch off.
  So the first restart launched outside tenter and recorded `Tented: false`,
  and the second failed login was correctly not renewed, which left the run to time out.
  The row's setup now turns the tenting switch on, with a tenter that finds and checks cleanly, so the restart stays inside tenter.
  The product code is unchanged and no assertion is loosened.
  Commit `68722570f`.

## Verification

`lym gate test --gate darn-write` passes: tier1 ran 2968 tests with 0 failures, and the tier0 guard tests ran 197 with 0 failures.

## Left

None.
