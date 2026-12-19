# P2 Make the gates fast again

Rendered 2026-12-19 13:27 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Cut the git calls of the hub builder, the board engine and the landing code** | [`boardengine-git-calls-rest`](design-boardengine-git-calls-rest.md) | darn · solid | halted · Code-Bouncer | neve | `B [2]` | 54m<br>38m | testkit, board |
| T4 | **Fix the flaky reedcli Ctrl-C smoke subtest** | [`reedcli-ctrlc-smoke-flaky`](design-reedcli-ctrlc-smoke-flaky.md) | darn · light | landing · Finalize | neve | `B [2]` | 40m<br>40m | testkit, reed |
| T10 | **Run internal/farmlive at release, not in every gate** | [`farmlive-release-only`](design-farmlive-release-only.md) | darn | Code-Burler-Review | neve | `B [2]` | 3h<br>2h | gate, farm, deploy |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | T18<br>T6 |  |  | 25m<br>13m | dobby, batten |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>18h | dobby, batten |
