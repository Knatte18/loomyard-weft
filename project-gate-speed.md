# P2 Make the gates fast again

Rendered 2026-12-18 11:18 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 1d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **One-repository hubforge templates; fabricengine, pairteardown and landingshed tests on shared templates** | [`hubforge-onerepo-fabric-teardown`](design-hubforge-onerepo-fabric-teardown.md)<br>[Sketch](decision-hubforge-onerepo-fabric-teardown.md) | darn · light | Darn-Write | neve | `A [1]` | 22m<br>22m | testkit, fabric, landing, pattern, docs |
| T28 | **loomcli tests on shared hub templates; queue, parent push, reads and wiring rules into loomcore** | [`loomcli-core-landing-wiring`](design-loomcli-core-landing-wiring.md)<br>[Sketch](decision-loomcli-core-landing-wiring.md) | darn · light | Darn-Write | neve | `B [2]` | 4h<br>4h | loom, landing |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T48 | **loomcli records, history, await and pusher rules into loomcore; package target, builder cap and PATTERN-loom-core** | [`loomcli-core-records-await`](design-loomcli-core-records-await.md)<br>[Sketch](decision-loomcli-core-records-await.md) | darn · light | T28 |  |  | 4h<br>4h | loom, pattern |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Count direct process starts and timer waits in tests** | [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md) | darn · solid | T15<br>T30 |  |  | 1d<br>1d | testkit, gate |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T34 | **battencli, beamcli, boardengine and fabriccli tests on shared hubforge templates** | [`hubforge-batten-beam-board-fab`](design-hubforge-batten-beam-board-fab.md)<br>[Sketch](decision-hubforge-batten-beam-board-fab.md) | darn · light | T10<br>T26 |  |  | 22m<br>22m | batten, workspaces, board, fabric, docs |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Restructure the battencli and fabriccli tests after the hub templates** | [`batten-fabric-test-restructure`](design-batten-fabric-test-restructure.md) | darn · solid | T34 |  |  | 4h<br>22m | batten, fabric, testkit |

## Layer O (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T52 | **Skip probe passes for llm-driven running and spent-halted children** | [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md) | darn · solid | T13<br>T24<br>T25<br>T26<br>T27<br>T29<br>T5<br>T2<br>T56<br>T53<br>T55<br>T4<br>T8<br>T34 |  |  | 2h<br>21m | dobby, batten |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Timed gate calls go to the farm, not --host local**<br>• The darn stencils send every timed gate call to the hub machine; send them to the farm when one serves the package | [`timed-calls-on-farm`](design-timed-calls-on-farm.md) | darn · solid |  |  |  | 0m<br>0m | gate, farm, pattern |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 2h<br>2h | dobby, batten |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide Neve fallback -p after the tier2 parallelism bench** | [`neve-gate-paral-150fed-decisions`](design-neve-gate-paral-150fed-decisions.md) |  | 3h<br>3h |  |
