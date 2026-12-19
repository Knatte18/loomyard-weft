# P2 Make the gates fast again

Rendered 2026-12-19 11:25 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Name the slowest tests in lym gate report** | [`gate-report-slowest-tests`](design-gate-report-slowest-tests.md) | darn | Drift-Baseline | neve |  | 1h<br>1m | gate |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Rewrite internal/loomcli tests as broad flow tests** | [`loomcli-broad-flow-tests`](design-loomcli-broad-flow-tests.md) | darn |  | 1 |  | 0m<br>0m | testkit |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Read llm driver strand state from a file in battenshed: skip idle probe passes and fix the late-strand revive** | [`dobby-pass-wave-followup-0ae4d0`](design-dobby-pass-wave-followup-0ae4d0.md) | darn · solid | T14 |  |  | 14h<br>14h | dobby, batten |
| T9 | **Cut internal/gatecli test time to the 60 s package budget** | [`gatecli-test-cost-cut`](design-gatecli-test-cost-cut.md) | darn | T3 |  |  | 1h<br>1m | gate, testkit |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Run internal/farmlive at release, not in every gate** | [`farmlive-release-only`](design-farmlive-release-only.md) | darn | T9 |  |  | 1h<br>1m | gate, farm, deploy |

## Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **Rewrite internal/battencli tests as broad flow tests** | [`battencli-broad-flow-tests`](design-battencli-broad-flow-tests.md) | darn |  |  |  | 0m<br>0m | testkit |
| T16 | `draft` **Rewrite internal/boardengine tests as broad flow tests** | [`boardengine-broad-flow-tests`](design-boardengine-broad-flow-tests.md) | darn |  |  |  | 0m<br>0m | testkit |
| T17 | `draft` **Rewrite internal/fabriccli tests as broad flow tests** | [`fabriccli-broad-flow-tests`](design-fabriccli-broad-flow-tests.md) | darn |  |  |  | 0m<br>0m | testkit |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>16h | dobby, batten |
