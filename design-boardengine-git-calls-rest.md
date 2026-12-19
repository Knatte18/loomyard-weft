# Cut the git calls of the hub builder, the board engine and the landing code

`boardengine-git-calls-rest` · Task · enhancement, testkit, board · starting · Worktree-Create

Depends on: [`boardengine-broad-flow-tests`](design-boardengine-broad-flow-tests.md)

internal/boardengine still runs 4,090 tier1 git calls after boardengine-broad-flow-tests (from 5,382).
The run's census: 2,046 by the code under test, 543 by hub template builds, 539 by the fixtures of the shared eight-pair reconcile hub.

Work:

1. Cut the git calls of the shared hub builder (template builds, the reconcile hub fixtures), which every test package that builds hubs pays.
2. Batch or move in process the git calls boardengine itself runs, as df347ad19 did for config and remote reads.

Measure with `lym gate report`'s package_costs row.

3. The landing code's git: `internal/loomcli`'s three landing flows (TestFinalizeQueue_RunsLandOverOneHub, TestParentPush_HeldLandingsSettleWithTheirDoneWrites, TestLocalLanding_FlowOverOneHub) cost about 1,960 tier1 git processes, almost all run by the landing code itself (`internal/landingshed`, `internal/runpusher`). After loomcli-broad-flow-tests the package runs 7,157 tier1 and 8,281 tier2 git calls.

The broad-flow rewrites showed that fixtures are the smaller share: most git calls in these packages are run by the production code, so batching or moving those calls in process is what cuts gate time now.

4. The pair builds of `internal/battencli`'s flows: after battencli-broad-flow-tests the package runs 5,464 tier1 git calls (from 8,476), most of them in per-flow pair builds, which the shared hub builder of item 1 would cut.

The change is wide: keep the plan yourself and hand each area (hub builder, board engine, landing code) to its own subagent through the Agent tool (operator, 2026-12-19).

## Carried from boardengine-broad-flow-tests (round 3, accepted at the hard cap)

- `internal/boardengine/originreconcile_integration_test.go`: move `boardkit.InstallReplay(t)` from the top of TestReconcileOrigin_EndedRuns into each of its three subtests, right after each takes its hub, as TestReconcileOrigin_OwnedElsewhere does (PATTERN-test-isolation: take copies before installing a process-global seam).
- `internal/boardengine/ownerset_integration_test.go`: have buildOwnerFixture return its *ownerFixture, keep it on ownerTemplate, and derive the copy's bare, boardDir and otherDir in newOwnerFixture through filepath.Rel from the template root, dropping the repeated "side", "hub", "other" and "remote.git" literals (PATTERN-code-conventions, named constants).
