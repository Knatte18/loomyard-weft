# Fix three tier 2 tests that recur as flaky failures

Three of the tests that most often fail the tier 2 run of Finalize and pass on a re-run get a fix.
Each fix removes a cause found in the test, and no production code changes.
In the week of 2026-12-05 to 2026-12-11, 106 landed runs had a failing tier 2 test outside `cmd/lym` and `internal/pattern`,
and 45 of 296 landings carried a `## Flaky test failures` section.
The three tests failed in 14, 8 and 6 distinct runs.

## TestArea (`internal/areacli`)

- A host-shell write that commits to the hub starts the board's detached background pusher, which outlives the verb.
  `lym area start` refuses while a lym process runs outside the area, so a pusher still up is one cause of the start step's failure; it need not be the only one.
  The rig now sets `FABRIC_SKIP_PUSH=1` in the hub's environment, so no pusher starts.
- Every step after `StartBootsAServerInsideTheDomain` runs inside the area that step starts.
  When the start or boot failed, each later step waited out its own bound.
  The test now returns after that step unless the boot call succeeded.

## TestModule_RelaysAQuestionThroughTheOrch (`internal/autonomyengine`)

The removed-holder step took a fixed number of clock steps, and the second one could come before the sweep had rearmed.
`chaseUntilUnanswered` and `sweepStep` become one helper, `stepUntilUnanswered(id, keep)`.
It steps the clock by each wait `keep` accepts until the forward shows as unanswered, so the number of steps is no longer fixed.
The chaser holds the forward too and logs the same event, so the step now also reads the forward's `unanswered` log entries.
It requires the reason `creelengine.UnansweredHolderGone`, which the removed-holder sweep passes when it settles a forward.

## TestGateTest_DetachedRun_FrontLifeCycle (`internal/gatecli`)

The passed-lease step held its run with a 300 ms cap and a 700 ms grace.
On a loaded machine the lease could pass before the runner started the tier, which abandoned the run before its tier ran.
The step now holds the run with a 1 minute grace and calls `expireLease` itself once the tier runs.
The `leaseCap` constant goes, and `abandonGrace` moves to 1 minute.

## Not fixed

The change does not touch `TestRunnerMode`, `TestFarmFlowsOnOneLiveFarm` or `TestSmokeProviderlessHubFlows`.
The author found no cause in the gate run logs that the change could remove for them; no record of that reading ships with the change.
`TestArea` may also still fail when a tmux server stands outside the area after `lym area stop`; the author did not find what starts that server.
No regression check ran, and no figures show the failure rate before or after.

## To check by hand

- `internal/autonomyengine/module_test.go`, the removed-holder step:
  confirm the step cannot pass through the chaser's settle.
  It requires the reason `UnansweredHolderGone`.
  Not run: break `internal/creelengine/sweep.go` so it settles with `UnansweredNoReply` and confirm the test fails.
- `TestArea` in `internal/areacli/area_test.go`: the failures on a tmux server outside the area stay open.
- `TestSmokeProviderlessHubFlows` in `internal/loomcli`: it gets no change.
  In the author's reading of the gate logs, its failures were a prebuilt lym binary gone when the test ran it, and `reed status` finding no session.
- `TestRunnerMode` in `internal/farmserve`: it gets no change.
  Its failure, a kill by the memory cap, stays open.

## Merge danger

**Door:** two-way
**Blast radius:** tests
