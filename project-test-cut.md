# P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine

Rendered 2026-12-23 15:48 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-cut`](design-test-cut.md) · Age 4d · Owner `neve`

Test code outweighs production code (about 726,000 lines against 630,000 on 2026-12-19), built up from one narrow test per fix and finding.
Each member task cuts one area the way the fabric engine was cut: rules moved into pure functions with table tests, a shared rig, a few broad flows, and the narrow tests deleted.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **gitrepo: remove the dead push code and fold the read, parity and tree stream tests** | [`cut-gitrepo-dead-push-reads`](design-cut-gitrepo-dead-push-reads.md)<br>[Sketch](decision-cut-gitrepo-dead-push-reads.md) | darn · light | starting · Open-IDE | neve |  | 8h<br>8h | git |
| T19 | **fabriccore: one walk driver, the small tables trimmed and two unused fields gone** | [`cut-fabriccore-small-tables`](design-cut-fabriccore-small-tables.md)<br>[Sketch](decision-cut-fabriccore-small-tables.md) | darn · light | starting · Seed-IDE | neve |  | 8h<br>8h | fabric |
| T22 | **fabriccli: trim the tier0 tests to the guards the package owns** | [`cut-fabriccli-tier0`](design-cut-fabriccli-tier0.md)<br>[Sketch](decision-cut-fabriccli-tier0.md) | darn · light | starting · Worktree-Create | neve |  | 8h<br>0m | fabric |
| T24 | **pairteardown: extend the three tier2 flows, trim the tables over fakes and drop pairRemover** | [`cut-teardown-tests`](design-cut-teardown-tests.md)<br>[Sketch](decision-cut-teardown-tests.md) | darn · light | starting · Worktree-Create | neve |  | 8h<br>0m | landing |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Remove Webster and build every plan with Weaver**<br>• Move the few things Weaver and other code still use out of the webster packages, then delete Webster, its command, config, stencils and tests. | [`remove-webster`](design-remove-webster.md) | darn · solid |  | 1 |  | 17m<br>17m | webster, weaver, loom, shed |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **gitrepo: fold the local write, push, fetch and lock tests into their flows** | [`cut-gitrepo-writes-push`](design-cut-gitrepo-writes-push.md)<br>[Sketch](decision-cut-gitrepo-writes-push.md) | darn · light | T16 |  |  | 8h<br>0m | git |
| T20 | **fabriccore: trim the push, pull, Bolt, merge, removal, teardown and takeover tables** | [`cut-fabriccore-push-merge`](design-cut-fabriccore-push-merge.md)<br>[Sketch](decision-cut-fabriccore-push-merge.md) | darn · light | T19 |  |  | 8h<br>0m | fabric |
| T23 | **fabriccli: gather the hub tests in the add, push and sync flow and delete the rest** | [`cut-fabriccli-flows`](design-cut-fabriccli-flows.md)<br>[Sketch](decision-cut-fabriccli-flows.md) | darn · light | T22 |  |  | 8h<br>0m | fabric |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **landingshed: real-gate steps in TestFinalize_OverRealHub, and the Finalize tests they replace** | [`cut-landing-finalize-flow`](design-cut-landing-finalize-flow.md)<br>[Sketch](decision-cut-landing-finalize-flow.md) | darn · light | T1<br>T6 |  |  | 8h<br>0m | landing |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **landingshed: trim the gate, fixer, batch, queue and parent lock tests** | [`cut-landing-gate-queue`](design-cut-landing-gate-queue.md)<br>[Sketch](decision-cut-landing-gate-queue.md) | darn · light | T25 |  |  | 8h<br>0m | landing |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **landingshed: trim the pull-request, description and config tests and move the notice's key choice** | [`cut-landing-pr-config`](design-cut-landing-pr-config.md)<br>[Sketch](decision-cut-landing-pr-config.md) | darn · light | T26 |  |  | 8h<br>0m | landing |
