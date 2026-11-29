# Flaky test: battencli landed-pair readopt subtest depends on another test registering the Bolt replayer

`readopt-test-needs-replayer` · Task · bug, batten, testkit · draft

Depends on: [`fabric-core-merge-landing`](design-fabric-core-merge-landing.md)

Imported from [issue #310](https://github.com/Knatte18/loomyard/issues/310).

## What happened

The first tier1 run of a webster verify gate failed on
`TestBattenIntegration_GoneTaskWorktree/ALandedPairIsRestoredFromItsArchiveTagAndReadopted`
in `internal/battencli/readopt_integration_test.go`. The rerun passed.

Excerpt of the failure report:

```text
internal/battencli TestBattenIntegration_GoneTaskWorktree/ALandedPairIsRestoredFromItsArchiveTagAndReadopted:
  readopt_integration_test.go:248: notices = 0 and failed-stop commits = 0; want 1 and 1
  readopt_integration_test.go:256: ownerPreflight() = "battencli: origin reconcile of \"landed-pair\" failed:
    fabricengine: no Bolt replayer registered: the lym root pre-run registers the replayers through
    RegisterBoltReplayer, and a test binary registers what it needs, boardkit.InstallReplay registering the board's; ..."
```

## Why it is abnormal

The subtest reaches a Bolt replay but does not call `boardkit.InstallReplay` itself.
The registration is process-wide, so the subtest passes only when another test in the same binary registered it first.
Its siblings run in parallel, which makes the result depend on scheduling order.
The cause is read from the failure message and the test file; it was not reproduced in isolation.

The failure is unrelated to the task that hit it, costs a full verify rerun when it strikes,
and was recorded only as a flaky package.

## What to do

Call `boardkit.InstallReplay` in that subtest.
Check the other subtests of `internal/battencli` that reach a Bolt replay for the same omission,
for example by running each alone.

Provenance: task slug `fabric-core-teardown`; note `webster-verify-triage.md`.
