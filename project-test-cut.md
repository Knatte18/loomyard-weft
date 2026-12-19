# P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine

Rendered 2026-12-19 20:28 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-cut`](design-test-cut.md) · Age 6h · Owner `neve`

Test code outweighs production code (about 726,000 lines against 630,000 on 2026-12-19), built up from one narrow test per fix and finding.
Each member task cuts one area the way the fabric engine was cut: rules moved into pure functions with table tests, a shared rig, a few broad flows, and the narrow tests deleted.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (11)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fold hubreconcile tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/hubreconcile processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-hubreconcile`](design-test-fold-hubreconcile.md) | darn | starting · Worktree-Create | neve |  | 2m<br>2m | testkit |
| T9 | **Replace webster's narrow tests with broad flows** | [`test-cut-webster`](design-test-cut-webster.md)<br>[Sketch](decision-test-cut-webster.md) | tapestry · light | Code-Burler-Fix | neve | `B [2]` | 6h<br>6h | testkit |
| T10 | **Replace gatecli's and the report engine's narrow tests with broad flows** | [`test-cut-gate-report`](design-test-cut-gate-report.md)<br>[Sketch](decision-test-cut-gate-report.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 6h<br>5h | testkit |
| T11 | **Replace reed's narrow tests with broad flows** | [`test-cut-reed`](design-test-cut-reed.md)<br>[Sketch](decision-test-cut-reed.md) | tapestry · light | Code-Burler-Fix | neve | `B [2]` | 6h<br>6h | testkit |
| T12 | **Replace the dobby's and batten's narrow tests with broad flows** | [`test-cut-dobby-batten`](design-test-cut-dobby-batten.md)<br>[Sketch](decision-test-cut-dobby-batten.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 6h<br>6h | testkit |
| T13 | **Fold ideengine narrow tests into a few broad flows that build hubs once**<br>• Pilot of the second test-cut wave: cut ideengine processes and git setups by folding per-subtest hub builds into a few broad flows<br>• `beam: land_notice on` | [`test-fold-ideengine`](design-test-fold-ideengine.md) | darn | Code-Burler-Fix | neve | `A [1]` | 29m<br>23m | testkit |
| T14 | **Replace board, creel and Slack narrow tests with broad flows** | [`test-cut-board-creel-slack`](design-test-cut-board-creel-slack.md)<br>[Sketch](decision-test-cut-board-creel-slack.md) | tapestry · light | Code-Burler-Review | neve | `A [1]` | 6h<br>6h | testkit |
| T15 | **Replace the shed packages' narrow tests with broad flows** | [`test-cut-shed`](design-test-cut-shed.md)<br>[Sketch](decision-test-cut-shed.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 6h<br>6h | testkit |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md)<br>[Sketch](decision-test-cut-landing-fabric.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 6h<br>5h | testkit |
| T17 | **Replace loom and plan narrow tests with broad flows** | [`test-cut-loom-plan`](design-test-cut-loom-plan.md)<br>[Sketch](decision-test-cut-loom-plan.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 6h<br>6h | testkit |
| T19 | **Replace cmd/lym, drift, farmserve, orch and beam narrow tests with broad flows** | [`test-cut-cli-misc`](design-test-cut-cli-misc.md)<br>[Sketch](decision-test-cut-cli-misc.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 6h<br>6h | testkit |

## Ready (13)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Fold machinecli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/machinecli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-machinecli`](design-test-fold-machinecli.md) | darn |  | 1 |  | 1m<br>1m | testkit |
| T22 | **Fold cleanupcli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/cleanupcli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-cleanupcli`](design-test-fold-cleanupcli.md) | darn |  | 2 |  | 1m<br>1m | testkit |
| T23 | **Fold adoptcli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/adoptcli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-adoptcli`](design-test-fold-adoptcli.md) | darn |  | 3 |  | 1m<br>1m | testkit |
| T24 | **Fold hubgeom tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/hubgeom processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-hubgeom`](design-test-fold-hubgeom.md) | darn |  | 4 |  | 1m<br>1m | testkit |
| T25 | **Fold viewcli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/viewcli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-viewcli`](design-test-fold-viewcli.md) | darn |  | 5 |  | 1m<br>1m | testkit |
| T26 | **Fold tendercli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/tendercli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-tendercli`](design-test-fold-tendercli.md) | darn |  | 6 |  | 1m<br>1m | testkit |
| T27 | **Fold heddleengine tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/heddleengine processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-heddleengine`](design-test-fold-heddleengine.md) | darn |  | 7 |  | 1m<br>1m | testkit |
| T28 | **Fold hardencli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/hardencli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-hardencli`](design-test-fold-hardencli.md) | darn |  | 8 |  | 1m<br>1m | testkit |
| T29 | **Fold runpusher tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/runpusher processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-runpusher`](design-test-fold-runpusher.md) | darn |  | 9 |  | 1m<br>1m | testkit |
| T30 | **Fold shedcli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/shedcli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-shedcli`](design-test-fold-shedcli.md) | darn |  | 10 |  | 1m<br>1m | testkit |
| T31 | **Fold preflight tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/preflight processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-preflight`](design-test-fold-preflight.md) | darn |  | 11 |  | 1m<br>1m | testkit |
| T32 | **Fold forkaudit tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut tools/forkaudit processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-forkaudit`](design-test-fold-forkaudit.md) | darn |  | 12 |  | 1m<br>1m | testkit |
| T33 | **Fold tenting tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/tenting processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-tenting`](design-test-fold-tenting.md) | darn |  | 13 |  | 1m<br>1m | testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **driftcli integration tests repeat the engine capture and compare cases**<br>• internal/driftcli integration tests repeat capture and compare cases that internal/driftengine flows now hold | [`driftcli-repeats-engine-cases`](design-driftcli-repeats-engine-cases.md) | darn · light | T19 |  |  | 3h<br>2h | drift |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T34 | **Fold verifytree tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/verifytree processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-verifytree`](design-test-fold-verifytree.md) | darn | T6 |  |  | 1m<br>0m | testkit |

## Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T35 | `draft` **Fold heddlecli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/heddlecli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-heddlecli`](design-test-fold-heddlecli.md) | darn |  |  |  | 1m<br>1m | testkit |
| T36 | `draft` **Fold preflightshed tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/preflightshed processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-preflightshed`](design-test-fold-preflightshed.md) | darn |  |  |  | 1m<br>1m | testkit |
| T37 | `draft` **Fold configcli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/configcli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-configcli`](design-test-fold-configcli.md) | darn |  |  |  | 0m<br>0m | testkit |
