# P2 Make the gates fast again

Rendered 2026-12-19 13:01 UTC; every age below is as of then.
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
| T1 | **Read llm driver strand state from a file in battenshed: skip idle probe passes and fix the late-strand revive** | [`dobby-pass-wave-followup-0ae4d0`](design-dobby-pass-wave-followup-0ae4d0.md) | darn · solid | halted · Code-Bouncer | neve | `A [1]` | 16h<br>16h | dobby, batten |
| T3 | **Cut the git calls of the hub builder, the board engine and the landing code** | [`boardengine-git-calls-rest`](design-boardengine-git-calls-rest.md) | darn · solid | Darn-Write | neve | `A [1]` | 28m<br>12m | testkit, board |
| T4 | **Fix the flaky reedcli Ctrl-C smoke subtest** | [`reedcli-ctrlc-smoke-flaky`](design-reedcli-ctrlc-smoke-flaky.md) | darn · light | Darn-Write | neve | `A [1]` | 15m<br>14m | testkit, reed |
| T10 | **Run internal/farmlive at release, not in every gate** | [`farmlive-release-only`](design-farmlive-release-only.md) | darn | Darn-Write | neve | `A [1]` | 3h<br>1h | gate, farm, deploy |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>18h | dobby, batten |
| E4 |  | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) |  | 0m<br>0m | dobby, batten |
