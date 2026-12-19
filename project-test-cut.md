# P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine

Rendered 2026-12-19 17:30 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-cut`](design-test-cut.md) · Age 3h · Owner `neve`

Test code outweighs production code (about 726,000 lines against 630,000 on 2026-12-19), built up from one narrow test per fix and finding.
Each member task cuts one area the way the fabric engine was cut: rules moved into pure functions with table tests, a shared rig, a few broad flows, and the narrow tests deleted.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (9)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Replace the shuttle engine's narrow tests with broad flows** | [`test-cut-shuttle`](design-test-cut-shuttle.md)<br>[Sketch](decision-test-cut-shuttle.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 3h<br>3h | testkit |
| T9 | **Replace webster's narrow tests with broad flows** | [`test-cut-webster`](design-test-cut-webster.md)<br>[Sketch](decision-test-cut-webster.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 3h<br>3h | testkit |
| T10 | **Replace gatecli's and the report engine's narrow tests with broad flows** | [`test-cut-gate-report`](design-test-cut-gate-report.md)<br>[Sketch](decision-test-cut-gate-report.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 3h<br>2h | testkit |
| T11 | **Replace reed's narrow tests with broad flows** | [`test-cut-reed`](design-test-cut-reed.md)<br>[Sketch](decision-test-cut-reed.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 3h<br>3h | testkit |
| T12 | **Replace the dobby's and batten's narrow tests with broad flows** | [`test-cut-dobby-batten`](design-test-cut-dobby-batten.md)<br>[Sketch](decision-test-cut-dobby-batten.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 3h<br>3h | testkit |
| T14 | **Replace board, creel and Slack narrow tests with broad flows** | [`test-cut-board-creel-slack`](design-test-cut-board-creel-slack.md)<br>[Sketch](decision-test-cut-board-creel-slack.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 3h<br>3h | testkit |
| T15 | **Replace the shed packages' narrow tests with broad flows** | [`test-cut-shed`](design-test-cut-shed.md)<br>[Sketch](decision-test-cut-shed.md) | tapestry · light | halted · Weave · Weaver | neve | `B [2]` | 3h<br>3h | testkit |
| T17 | **Replace loom and plan narrow tests with broad flows** | [`test-cut-loom-plan`](design-test-cut-loom-plan.md)<br>[Sketch](decision-test-cut-loom-plan.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 3h<br>3h | testkit |
| T19 | **Replace cmd/lym, drift, farmserve, orch and beam narrow tests with broad flows** | [`test-cut-cli-misc`](design-test-cut-cli-misc.md)<br>[Sketch](decision-test-cut-cli-misc.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 3h<br>3h | testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md) | tapestry · light | T18 |  |  | 3h<br>2h | testkit |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **driftcli integration tests repeat the engine capture and compare cases**<br>• internal/driftcli integration tests repeat capture and compare cases that internal/driftengine flows now hold | [`driftcli-repeats-engine-cases`](design-driftcli-repeats-engine-cases.md) | darn · light | T19 |  |  | 11m<br>0m | drift |

## Operator steps (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Decide on a second test-cut batch from test-cut-shuttle's result** | [`test-cut-second-wave`](design-test-cut-second-wave.md) | T1 |  | 1h<br>1h | testkit |
