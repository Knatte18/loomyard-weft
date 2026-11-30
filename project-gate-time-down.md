# P1 Cut gate, test and verify time

Rendered 2026-11-30 19:24 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-time-down`](design-gate-time-down.md) · Age 2h · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

## Aim

Bring the time darn and tapestry runs spend in test gates back down: verify gates in `Darn-Write` and `Code-Burler-Fix`, agents' own gate calls, slot waits and the `Finalize` gate.

## Sources

- `docs/research/darn-slowdown-study.md`: the median darn run went from 29 to 64 minutes from W44 to W48, mostly gate time.
- `gate-cpu-study`: where gate CPU time goes and ranked ways to cut it, including whether `6c5727df0` (one test binary per package) caused the W44 to W45 jump.

Each finding is its own note in this project; the operator promotes and releases them.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Give tier0 its test result cache back**<br>• Each tier gets its own go test arguments and tier0 drops -count=1, so unchanged packages stop relinking and rerunning | [`tier-result-cache-back`](design-tier-result-cache-back.md) | darn · solid | landing · Finalize | neve | 2h<br>1h | gate, testkit |
| T11 | **Profile the CPU the hub services use**<br>• The hub services took 12 % of busy CPU; lym loom step ran at a full CPU for 50 s | [`hub-services-cpu-profile`](design-hub-services-cpu-profile.md) | darn · docs | landing · Finalize | neve | 1h<br>1h | loom, dobby, creel |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Replace waits in the slow tier2 smoke tests**<br>• Two loomcli smoke tests take 31 to 35 s each and loomcli is the wall of tier2 | [`tier2-waiting-smoke-tests`](design-tier2-waiting-smoke-tests.md) | darn · light |  | 1 | 1h<br>1h | testkit, reed |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Link each test binary once per gate call**<br>• 24 % of package launches repeat a package another tier of the same call already linked | [`one-link-per-gate-call`](design-one-link-per-gate-call.md) | darn · solid | T6 |  | 1h<br>1h | gate |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Cut the fabric test code that fabric-core-pull-replay grew** | [`fabric-pull-replay-test-growth`](design-fabric-pull-replay-test-growth.md) | darn · light | T27<br>T28 |  | 7h<br>2h | fabric, testkit |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | darn · light | T28<br>T8<br>T12 |  | 1d<br>1h | gate, fabric, loom |

## Bugs (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B14 |  | **The dobby logs a kept landed pair as removed and retries it** | [`teardown-logs-kept-pair-removed`](design-teardown-logs-kept-pair-removed.md) | 10m<br>10m | dobby |

## Enhancements (8)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Turn tier0 test cache on and watch the build cache grow** | [`tier0-cache-on-and-measure`](design-tier0-cache-on-and-measure.md) | T6 | 44m<br>44m | gate |
| E8 |  | **Gate runs inside card Verify and drift steps keep no test cache** | [`verify-gate-keeps-test-cache`](design-verify-gate-keeps-test-cache.md) | T6 | 18m<br>18m | gate |
| E9 |  | **Bound the dropped-entry check's walk of the records history** | [`record-history-check-cpu`](design-record-history-check-cpu.md) |  | 10m<br>10m | loom |
| E10 |  | **Draw the overview without judging the runs a second time** | [`overview-repeats-dobby-work`](design-overview-repeats-dobby-work.md) |  | 10m<br>10m | batten |
| E11 |  | **Make a dobby tick judge only the runs that changed** | [`dobby-tick-judges-all-runs`](design-dobby-tick-judges-all-runs.md) |  | 10m<br>10m | dobby |
| E12 |  | **List creel's strands without a tmux status per worktree** | [`creel-daemon-idle-cpu`](design-creel-daemon-idle-cpu.md) |  | 10m<br>10m | creel |
| E13 |  | **Stop the reed watchdog rereading whole transcripts** | [`watchdog-reads-transcripts`](design-watchdog-reads-transcripts.md) |  | 10m<br>10m | reed |
| E14 |  | **Add a CPU profile hook to lym** | [`pprof-hook`](design-pprof-hook.md) |  | 10m<br>10m | loom |
