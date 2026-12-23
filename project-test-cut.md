# P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine

Rendered 2026-12-23 07:38 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-cut`](design-test-cut.md) · Age 3d · Owner `neve`

Test code outweighs production code (about 726,000 lines against 630,000 on 2026-12-19), built up from one narrow test per fix and finding.
Each member task cuts one area the way the fabric engine was cut: rules moved into pure functions with table tests, a shared rig, a few broad flows, and the narrow tests deleted.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Design a proper test cut of the landing, fabric and git packages**<br>• Redoes the reverted test-cut-landing-fabric; the operator reviews the Sketch before anything is built. | [`landing-fabric-cut-redo`](design-landing-fabric-cut-redo.md)<br>[Sketch](decision-landing-fabric-cut-redo.md) | raddle | Raddle-File | neve | `A [1]` | 14h<br>20m | testkit, landing, fabric, git |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **gitrepo: remove the dead push code and fold the read, parity and tree stream tests** | [`cut-gitrepo-dead-push-reads`](design-cut-gitrepo-dead-push-reads.md)<br>[Sketch](decision-cut-gitrepo-dead-push-reads.md) | darn · light | T10 |  |  | 0m<br>0m | git |
| T19 | **fabriccore: one walk driver, the small tables trimmed and two unused fields gone** | [`cut-fabriccore-small-tables`](design-cut-fabriccore-small-tables.md)<br>[Sketch](decision-cut-fabriccore-small-tables.md) | darn · light | T10 |  |  | 0m<br>0m | fabric |
| T22 | **fabriccli: trim the tier0 tests to the guards the package owns** | [`cut-fabriccli-tier0`](design-cut-fabriccli-tier0.md)<br>[Sketch](decision-cut-fabriccli-tier0.md) | darn · light | T10 |  |  | 0m<br>0m | fabric |

## Layer B (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **gitrepo: fold the local write, push, fetch and lock tests into their flows** | [`cut-gitrepo-writes-push`](design-cut-gitrepo-writes-push.md)<br>[Sketch](decision-cut-gitrepo-writes-push.md) | darn · light | T16 |  |  | 0m<br>0m | git |
| T20 | **fabriccore: trim the push, pull, Bolt, merge, removal, teardown and takeover tables** | [`cut-fabriccore-push-merge`](design-cut-fabriccore-push-merge.md)<br>[Sketch](decision-cut-fabriccore-push-merge.md) | darn · light | T19 |  |  | 0m<br>0m | fabric |
| T23 | **fabriccli: gather the hub tests in the add, push and sync flow and delete the rest** | [`cut-fabriccli-flows`](design-cut-fabriccli-flows.md)<br>[Sketch](decision-cut-fabriccli-flows.md) | darn · light | T22 |  |  | 0m<br>0m | fabric |
| T24 | **pairteardown: extend the three tier2 flows, trim the tables over fakes and drop pairRemover** | [`cut-teardown-tests`](design-cut-teardown-tests.md)<br>[Sketch](decision-cut-teardown-tests.md) | darn · light | T10<br>T39 |  |  | 0m<br>0m | landing |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **landingshed: real-gate steps in TestFinalize_OverRealHub, and the Finalize tests they replace** | [`cut-landing-finalize-flow`](design-cut-landing-finalize-flow.md)<br>[Sketch](decision-cut-landing-finalize-flow.md) | darn · light | T10<br>T1<br>T6 |  |  | 0m<br>0m | landing |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **landingshed: trim the gate, fixer, batch, queue and parent lock tests** | [`cut-landing-gate-queue`](design-cut-landing-gate-queue.md)<br>[Sketch](decision-cut-landing-gate-queue.md) | darn · light | T25 |  |  | 0m<br>0m | landing |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **landingshed: trim the pull-request, description and config tests and move the notice's key choice** | [`cut-landing-pr-config`](design-cut-landing-pr-config.md)<br>[Sketch](decision-cut-landing-pr-config.md) | darn · light | T26 |  |  | 0m<br>0m | landing |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | `draft` **Measure what the cut test suites no longer catch, with small faults put in on purpose**<br>• 60 small faults in the shed, webster and loom packages, run against the tests before and after each cut | [`test-cut-fault-study`](design-test-cut-fault-study.md) | darn · research |  |  |  | 23m<br>23m | testkit |
