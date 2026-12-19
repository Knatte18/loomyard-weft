# P2 Make the gates fast again

Rendered 2026-12-19 12:37 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Read llm driver strand state from a file in battenshed: skip idle probe passes and fix the late-strand revive** | [`dobby-pass-wave-followup-0ae4d0`](design-dobby-pass-wave-followup-0ae4d0.md) | darn · solid | Darn-Write | neve | `A [1]` | 15h<br>15h | dobby, batten |
| T4 | **Rewrite internal/loomcli tests as broad flow tests** | [`loomcli-broad-flow-tests`](design-loomcli-broad-flow-tests.md) | darn | landing · Finalize | neve | `B [2]` | 1h<br>1h | testkit |
| T9 | **Cut internal/gatecli test time to the 60 s package budget** | [`gatecli-test-cost-cut`](design-gatecli-test-cost-cut.md) | darn | Code-Burler-Review | neve | `B [2]` | 2h<br>1h | gate, testkit |
| T11 | **Rewrite internal/battencli tests as broad flow tests** | [`battencli-broad-flow-tests`](design-battencli-broad-flow-tests.md) | darn | halted · Code-Bouncer | neve | `B [2]` | 1h<br>1h | testkit |
| T16 | **Rewrite internal/boardengine tests as broad flow tests** | [`boardengine-broad-flow-tests`](design-boardengine-broad-flow-tests.md) | darn | Code-Burler-Review | neve | `A [1]` | 1h<br>1h | testkit |
| T17 | **Rewrite internal/fabriccli tests as broad flow tests** | [`fabriccli-broad-flow-tests`](design-fabriccli-broad-flow-tests.md) | darn | landing · Finalize | neve | `B [2]` | 1h<br>1h | testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Run internal/farmlive at release, not in every gate** | [`farmlive-release-only`](design-farmlive-release-only.md) | darn | T9 |  |  | 2h<br>1h | gate, farm, deploy |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Cut the git calls of the hub builder, the board engine and the landing code** | [`boardengine-git-calls-rest`](design-boardengine-git-calls-rest.md) | darn · solid |  |  |  | 5m<br>2m | testkit, board |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>17h | dobby, batten |
