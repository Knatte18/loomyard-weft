# P2 Make the gates fast again

Rendered 2026-12-17 14:36 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 5h · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Measure how much of the heaviest test packages git calls come from fixtures**<br>• Split the git calls of seven git-heavy test packages into fixture building and code under test, and recommend where to restructure | [`test-git-call-sources`](design-test-git-call-sources.md) | darn · research | landing · Finalize | neve | `B [2]` | 1h<br>1h | testkit, gate |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Cut the git calls of loomcli tests through a pure loom core and in-process reads**<br>• Restructure internal/loomcli the way fabricengine was cut: rules into loomcore, reads in process, broad flow tests | [`loomcli-test-restructure`](design-loomcli-test-restructure.md)<br>[Sketch](decision-loomcli-test-restructure.md) | raddle |  | 4 |  | 1h<br>32m | loom, testkit, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Cut internal/gatecli test cost in git calls, processes and sleep** | [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md) | darn · light | T14 |  |  | 4h<br>1h | testkit, gate |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Count direct process starts and timer waits in tests** | [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md) | darn · solid | T14<br>T15<br>T30<br>T32 |  |  | 3h<br>3h | testkit, gate |

## Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Decide on the fixture and git-layer findings of the git call sources study**<br>• Pairs built per test and the git layer lookups carry most of seven heavy packages git calls | [`test-git-call-sources-decisions`](design-test-git-call-sources-decisions.md) | T9 |  | 13m<br>13m |  |
