# P2 Make the gates fast again

Rendered 2026-12-17 12:18 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 3h · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **One tenter confinement per host step**<br>• A host step reuses one tenter confinement for all its git calls, so fabricengine gate time drops below the serial floor | [`host-step-one-confinement`](design-host-step-one-confinement.md) | darn · solid | halted · Code-Bouncer | neve | `A [1]` | 2h<br>2h | fabric, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Prune internal/gatecli to within 60 s** | [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md) | darn · light | T14 |  |  | 2h<br>2h | testkit, gate |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Count direct process starts and timer waits in tests** | [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md) | darn · solid | T14<br>T15<br>T30<br>T9<br>T32 |  |  | 1h<br>1h | testkit, gate |
