# P1 Cut gate, test and verify time

Rendered 2026-11-30 18:44 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-time-down`](design-gate-time-down.md) · Age 1h · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

## Aim

Bring the time darn and tapestry runs spend in test gates back down: verify gates in `Darn-Write` and `Code-Burler-Fix`, agents' own gate calls, slot waits and the `Finalize` gate.

## Sources

- `docs/research/darn-slowdown-study.md`: the median darn run went from 29 to 64 minutes from W44 to W48, mostly gate time.
- `gate-cpu-study`: where gate CPU time goes and ranked ways to cut it, including whether `6c5727df0` (one test binary per package) caused the W44 to W45 jump.

Each finding is its own note in this project; the operator promotes and releases them.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Give tier0 its test result cache back**<br>• Each tier gets its own go test arguments and tier0 drops -count=1, so unchanged packages stop relinking and rerunning | [`tier-result-cache-back`](design-tier-result-cache-back.md) | darn · solid | Darn-Write | neve | 1h<br>48m | gate, testkit |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Profile the CPU the hub services use**<br>• The hub services took 12 % of busy CPU; lym loom step ran at a full CPU for 50 s | [`hub-services-cpu-profile`](design-hub-services-cpu-profile.md) | darn · docs |  | 1 | 1h<br>49m | loom, dobby, creel |
| T12 | **Replace waits in the slow tier2 smoke tests**<br>• Two loomcli smoke tests take 31 to 35 s each and loomcli is the wall of tier2 | [`tier2-waiting-smoke-tests`](design-tier2-waiting-smoke-tests.md) | darn · light |  | 2 | 1h<br>49m | testkit, reed |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Link each test binary once per gate call**<br>• 24 % of package launches repeat a package another tier of the same call already linked | [`one-link-per-gate-call`](design-one-link-per-gate-call.md) | darn · solid | T6 |  | 1h<br>48m | gate |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Cut the fabric test code that fabric-core-pull-replay grew** | [`fabric-pull-replay-test-growth`](design-fabric-pull-replay-test-growth.md) | darn · light | T27<br>T28 |  | 6h<br>1h | fabric, testkit |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | darn · light | T28<br>T8<br>T12 |  | 1d<br>48m | gate, fabric, loom |

## Enhancements (1)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Turn tier0 test cache on and watch the build cache grow** | [`tier0-cache-on-and-measure`](design-tier0-cache-on-and-measure.md) | T6 | 3m<br>3m | gate |

## Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T1 | **Finalize runs tier0 only over the packages the merged diff reaches**<br>• Finalize tier0 runs all 217 packages; run only those the merged change reaches and keep the full set for upkeep | [`finalize-tier0-merged-scope`](design-finalize-tier0-merged-scope.md) | 1h<br>51m | gate, landing |
