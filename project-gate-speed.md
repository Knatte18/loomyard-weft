# P2 Make the gates fast again

Rendered 2026-12-18 17:09 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 1d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Restructure the battencli and fabriccli tests after the hub templates** | [`batten-fabric-test-restructure`](design-batten-fabric-test-restructure.md) | darn · solid | landing · Finalize | neve | `A [1]` | 10h<br>2h | batten, fabric, testkit |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Fold battencli verb runs that its census shows as its git bulk** | [`battencli-code-share-restructure`](design-battencli-code-share-restructure.md) | darn · light | T5<br>T2<br>T8 |  |  | 40m<br>24m | batten, testkit |
| T52 | **Skip probe passes for llm-driven running and spent-halted children** | [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md) | darn · solid | T8 |  |  | 8h<br>3h | dobby, batten |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T24 | **Broker smoke test fails under heavy load on its 3 s keep-warm cap** | [`creel-broker-smoke-load-flake`](design-creel-broker-smoke-load-flake.md) | darn · light | T1 |  |  | 1h<br>1h | creel, testkit |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 8h<br>8h | dobby, batten |
