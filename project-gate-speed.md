# P2 Make the gates fast again

Rendered 2026-12-17 09:43 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 34m · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **State the few-broad-tests rule once, in shipped lym, for every reader**<br>• The test rule sits in four places and misses the bug fragment; move it to one shipped fragment that each reader includes | [`test-rule-one-place`](design-test-rule-one-place.md) | darn · solid | landing · Finalize | neve | `A [1]` | 36m<br>32m | stencil, darn, loom, burler, pattern |
| T33 | **Merge or drop redundant tests in the heaviest packages**<br>• Every test rule judges only the diff, so old tests never get revised; prune the heaviest packages in the order the gate weight study ranks | [`test-prune-heavy-packages`](design-test-prune-heavy-packages.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 36m<br>23m | testkit, gate |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Hold each test package to its own speed per machine, so gates cannot grow slow again**<br>• A per-machine baseline per package; a touched package that runs over a factor of it fails the gate | [`gate-package-ratchet`](design-gate-package-ratchet.md) | darn · solid |  | 1 |  | 45m<br>18m | gate, testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **One tenter confinement per host step**<br>• A host step reuses one tenter confinement for all its git calls, so fabricengine gate time drops below the serial floor | [`host-step-one-confinement`](design-host-step-one-confinement.md) | darn · solid | T33 |  |  | 9m<br>9m | fabric, gate |
