# Fix three recurring flaky tests in areacli, autonomyengine and gatecli

Three integration tests failed again and again on correct code and passed on a re-run.
Each fix removes the cause in the test itself; no production code changes.

## TestArea (`internal/areacli`)

Every host-shell config write the rig makes before the first `lym area start` commits to the hub and starts the board's background pusher.
That pusher is a lym process under the hub, outside the area, so the start refused with
`area: the hub has processes outside the area: the lym process <pid>` whenever the pusher was still alive.
Every later subtest then waited out its one-minute bound, about fifteen minutes in all.

- The rig's host-side runs set `FABRIC_SKIP_PUSH=1`, so they start no pusher.
  Processes inside the area never take the variable, since the area keeps only `LYM_` variables and its grants.
- The flow returns once `StartBootsAServerInsideTheDomain` fails, since every later step runs in the area that step starts.

## TestModule_RelaysAQuestionThroughTheOrch (`internal/autonomyengine`)

The holder-gone step advanced the fake clock twice by the last sweep wait recorded so far.
When the removed-holder sweep had not yet armed its next timer, the first advance moved past nothing:
only one sweep ran, the holder was never confirmed gone, and the forward was never logged `unanswered`.
The step now advances by each new sweep wait until the event shows, as the chase step already did for the chaser.
The two stepping helpers are now one, `stepUntilUnanswered`, which takes the wait filter.

## TestGateTest_DetachedRun_FrontLifeCycle (`internal/gatecli`)

The passed-lease step gave its run a 300 ms cap and a 700 ms grace.
On a loaded machine the runner did not start the stand-in tier before that lease passed,
so the run was abandoned with no tier invocation, and the wait for one timed out after 30 s.
The step now holds the lease with a one-minute grace and passes it by hand once the tier runs,
as the later `--wait` line step already does.
The unused `leaseCap` and `abandonGrace` constants are gone.

## Design decisions

- `TestRunnerMode` (`internal/farmserve`) is left as it is.
  Its last failure is from 2026-12-06, after commit 5c9df5080 steadied its CPU watchdog row.
- `TestFarmFlowsOnOneLiveFarm` no longer exists: commit 34b2b4896 replaced it.
- `TestSmokeProviderlessHubFlows` (`internal/loomcli`) is left as it is.
  Its two failures since 2026-12-08 differ in cause: one is a prebuilt lym binary that was gone when the test ran it,
  and one is `reed status` finding no session; neither recurs enough to show its cause.
- A second, rarer failure of `TestArea` stays open:
  after `lym area stop` in `AHubRunningOutsideItsAreaNeedsAStop`, a tmux server outside the area still answers.
  The logs do not show what starts it again.
- The new grace in the lease step and the stepping in the autonomy test widen no assertion:
  each test checks the same outcome as before, and only how it waits for that outcome changed.

## Merge danger

**Door:** two-way
**Blast radius:** tests
