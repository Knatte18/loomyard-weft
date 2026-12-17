# P2 Make the gates fast again

Rendered 2026-12-17 09:19 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 10m · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **State the few-broad-tests rule once, in shipped lym, for every reader**<br>• The test rule sits in four places and misses the bug fragment; move it to one shipped fragment that each reader includes | [`test-rule-one-place`](design-test-rule-one-place.md) | darn · solid | starting · Worktree-Create | neve |  | 12m<br>7m | stencil, darn, loom, burler, pattern |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | **Merge or drop redundant tests in the heaviest packages**<br>• Every test rule judges only the diff, so old tests never get revised; prune the heaviest packages in the order the gate weight study ranks | [`test-prune-heavy-packages`](design-test-prune-heavy-packages.md) | darn · solid | T20 |  |  | 12m<br>7m | testkit, gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | `draft` **Hold each test package to its own speed per machine, so gates cannot grow slow again**<br>• A per-machine baseline per package; a touched package that runs over a factor of it fails the gate | [`gate-package-weight-study`](design-gate-package-weight-study.md) | darn · solid |  |  |  | 21m<br>0m | gate |
