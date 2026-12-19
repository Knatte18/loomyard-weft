# P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine

Rendered 2026-12-19 14:33 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-cut`](design-test-cut.md) · Age 22m · Owner `neve`

Test code outweighs production code (about 726,000 lines against 630,000 on 2026-12-19), built up from one narrow test per fix and finding.
Each member task cuts one area the way the fabric engine was cut: rules moved into pure functions with table tests, a shared rig, a few broad flows, and the narrow tests deleted.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Replace the shuttle engine's narrow tests with broad flows** | [`test-cut-shuttle`](design-test-cut-shuttle.md) | tapestry · light | Discussion-Burler-Review | neve | `B [2]` | 21m<br>13m | testkit |
| T9 | **Replace webster's narrow tests with broad flows** | [`test-cut-webster`](design-test-cut-webster.md) | tapestry · light | Discussion-Burler-Review | neve | `B [2]` | 13m<br>13m | testkit |
| T11 | **Replace reed's narrow tests with broad flows** | [`test-cut-reed`](design-test-cut-reed.md) | tapestry · light | Discussion-Burler-Review | neve | `B [2]` | 13m<br>13m | testkit |
| T12 | **Replace the dobby's and batten's narrow tests with broad flows** | [`test-cut-dobby-batten`](design-test-cut-dobby-batten.md) | tapestry · light | Discussion-Burler-Review | neve | `B [2]` | 12m<br>10m | testkit |
| T14 | **Replace board, creel and Slack narrow tests with broad flows** | [`test-cut-board-creel-slack`](design-test-cut-board-creel-slack.md) | tapestry · light | Discussion-Write | neve | `A [1]` | 12m<br>12m | testkit |
| T15 | **Replace the shed packages' narrow tests with broad flows** | [`test-cut-shed`](design-test-cut-shed.md) | tapestry · light | Discussion-Write | neve | `B [2]` | 12m<br>10m | testkit |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Replace loom and plan narrow tests with broad flows** | [`test-cut-loom-plan`](design-test-cut-loom-plan.md) | tapestry · light |  | 1 |  | 12m<br>12m | testkit |
| T19 | **Replace cmd/lym, drift, farmserve, orch and beam narrow tests with broad flows** | [`test-cut-cli-misc`](design-test-cut-cli-misc.md) | tapestry · light |  | 2 |  | 12m<br>12m | testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Keep test suites from regrowing: fix rows over new tests, and a test count baseline** | [`test-growth-guard`](design-test-growth-guard.md) | darn · light | T7 |  |  | 7m<br>7m | gate, testkit, pattern, heddle, docs |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Replace gatecli's and the report engine's narrow tests with broad flows** | [`test-cut-gate-report`](design-test-cut-gate-report.md) | tapestry · light | T7<br>T20 |  |  | 13m<br>7m | testkit |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md) | tapestry · light | T8<br>T18 |  |  | 12m<br>12m | testkit |
