# P2 Make the gates fast again

Rendered 2026-12-19 13:02 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Read llm driver strand state from a file in battenshed: skip idle probe passes and fix the late-strand revive** | [`dobby-pass-wave-followup-0ae4d0`](design-dobby-pass-wave-followup-0ae4d0.md) | darn · solid | landing · Finalize | neve | `A [1]` | 16h<br>16h | dobby, batten |
| T3 | **Cut the git calls of the hub builder, the board engine and the landing code** | [`boardengine-git-calls-rest`](design-boardengine-git-calls-rest.md) | darn · solid | Darn-Write | neve | `A [1]` | 30m<br>13m | testkit, board |
| T4 | **Fix the flaky reedcli Ctrl-C smoke subtest** | [`reedcli-ctrlc-smoke-flaky`](design-reedcli-ctrlc-smoke-flaky.md) | darn · light | Darn-Write | neve | `A [1]` | 16m<br>15m | testkit, reed |
| T10 | **Run internal/farmlive at release, not in every gate** | [`farmlive-release-only`](design-farmlive-release-only.md) | darn | Darn-Write | neve | `A [1]` | 3h<br>1h | gate, farm, deploy |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid |  |  |  | 1m<br>0m | dobby, batten |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>18h | dobby, batten |
