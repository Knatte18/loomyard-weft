# P2 Make the gates fast again

Rendered 2026-12-17 09:09 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 0m · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Find which test packages make the gates heavy, and how to cut them**<br>• Per-package gate time now against before, fabricengine first, with ranked cuts | [`gate-package-weight-study`](design-gate-package-weight-study.md) | darn · research |  | 5 |  | 11m<br>0m | gate |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | **Merge or drop redundant tests in the heaviest packages**<br>• Every test rule judges only the diff, so old tests never get revised; prune the heaviest packages in the order the gate weight study ranks | [`test-prune-heavy-packages`](design-test-prune-heavy-packages.md) | darn · solid | T11<br>T14<br>T15<br>T30<br>T20 |  |  | 2m<br>0m | testkit, gate |

## Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **State the few-broad-tests rule once, in shipped lym, for every reader**<br>• The test rule sits in four places and misses the bug fragment; move it to one shipped fragment that each reader includes | [`test-rule-one-place`](design-test-rule-one-place.md) | darn · solid | T11<br>T14<br>T17<br>T4<br>T10<br>T24<br>T25<br>T26<br>T12<br>T27<br>T30 |  |  | 2m<br>0m | stencil, darn, loom, burler, pattern |
