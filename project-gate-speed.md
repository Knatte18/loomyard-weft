# P2 Make the gates fast again

Rendered 2026-12-19 16:57 UTC; every age below is as of then.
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
| T8 | **Cut the git processes of a pair add in the fabric engine and the hub builder** | [`fixture-pair-add-cheap`](design-fixture-pair-add-cheap.md) | darn | landing · Finalize | neve | `A [1]` | 2h<br>1h | git, gate, testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Make a first push's tracking-ref and upstream-config writes in process** | [`fixture-pair-add-followup-603b7a`](design-fixture-pair-add-followup-603b7a.md) | darn · solid | T8 |  |  | 8m<br>7m | git |
