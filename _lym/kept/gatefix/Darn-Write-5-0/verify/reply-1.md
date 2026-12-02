No fix committed; the worktree is unchanged.

## Left: the first report's farm failures

The `internal/farmserve` integration failures in the report ran on Septim's farm and show `no space left on device` and runs "ended on killed" on the farm.
That is the farm machine's own state, not a defect in the change.
The re-run of `lym gate test --gate darn-write` did not reach the farm (it refused the lease, since the farm still held the older build and its gap), ran tier1 locally, and passed all of those tests.

## Left: `TestUpdate/ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen`

It fails at `internal/farmserve/update_integration_linux_test.go:284`.
The test waits for the first hub's state to read "takes at most one per 10m0s", the refusal the commit ff363680a removed.
With no gap, the first hub's caller, whose build differs from the farm's, is taken as soon as the farm drains, so the farm swaps back and the two callers' builds alternate.
Fixing the test means choosing what it asserts instead: a different final state, or a deterministic end to the alternation.
That changes the test's intended assertion, which is for the darn writer to decide.
Two ways to clear it: drop the first hub's reconnect after the second hub's update (stop its listener, as the last subtest does), asserting only the second hub's state and the install path;
or let the first hub's build be taken back and assert that.
