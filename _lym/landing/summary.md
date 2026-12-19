# loomcli tests: fold narrow tests into broader flows over fewer hubs

Test-only change to `internal/loomcli`.
Tests that each built their own fixture now run as steps of flows over shared hub copies and pairs,
because git process starts from per-test fixtures make the package costly to test.

- The queued-Finalize tests are one flow, `TestFinalizeQueue_RunsLandOverOneHub`.
  Its phases share state and depend on their order, which the test's doc comment explains.
- The parked-run, broker-run, pusher, parent-push and resume/origin-heal tests are merged the same way.
- The smoke flows use fewer pairs, and the stand-in shuttle scenarios run serially on one of them.
- The driver-bootstrap test copies the driver-strand hub template, which now probes provider startup on every poll.

## Git calls

The aim of halving the package's git calls per test run is not met:

| Test run | Before | After | Cut |
|---|---|---|---|
| Without the live-tmux tests | 7,763 | 7,157 | about 8% |
| With the live-tmux tests | 9,515 | 8,281 | about 13% |

The coverage of landing over a real hub is kept, and most of the remaining cost there is the git the landing code itself runs.

## Assertions dropped

- The parent-merge overview lint runs one scenario with two merges in place of four cases.
  The dropped cases are left to the headroom tests in `internal/pattern` and the plan-gate tests in `internal/loomshed`.
- The test-tier lint no longer checks a committed break, or that a committed tree passes without `--base`.
  The committed break is left to the changed-files tests in `internal/tierlint`.
- The headroom parity test loses its equal-size replacement case.
  The plan-gate tests in `internal/loomshed` cover the gate's side of it;
  that `validate-plan` also passes it is no longer asserted.
- The landing batch no longer lands its third run, whose assertions repeat the second member's.
- The PR-review mail test loses its separate once-per-head case, which the cleared-head case also asserts.

## To check

- Start over an existing status file, `TestLoomVerbsOverABadReedPair`:
  read that its second refused start is still there, with the same assertions as the first.
- Finalize merging onto a parent that owes a push, the transient-stop step in `landlocally_integration_test.go`:
  it asserts that run `two` lands after run `one` and records both landings, but not the merge commit's parent.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
