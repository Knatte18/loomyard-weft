# P1 Cut gate, test and verify time

Rendered 2026-11-30 20:28 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-time-down`](design-gate-time-down.md) · Age 3h · Owner `neve`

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
| T1 | **Cut the serial tail of internal/loomcli tests in tier2** | [`split-loomcli-tests`](design-split-loomcli-tests.md) | darn · light | Code-Burler-Review | neve | 18m<br>17m | gate, loom |
| T13 | **Link each test binary once per gate call**<br>• 24 % of package launches repeat a package another tier of the same call already linked | [`one-link-per-gate-call`](design-one-link-per-gate-call.md) | darn · solid | Darn-Write | neve | 2h<br>2h | gate |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Stop the reed watchdog rereading whole transcripts** | [`watchdog-reads-transcripts`](design-watchdog-reads-transcripts.md) | darn · light |  | 1 | 1h<br>13m | reed |
| T11 | **List creel's strands without a tmux status per worktree** | [`creel-daemon-idle-cpu`](design-creel-daemon-idle-cpu.md) | darn · light |  | 2 | 1h<br>13m | creel |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Cut the fabric test code that fabric-core-pull-replay grew** | [`fabric-pull-replay-test-growth`](design-fabric-pull-replay-test-growth.md) | darn · light | T28 |  | 8h<br>3h | fabric, testkit |
| T12 | **Bound the dropped-entry check's walk of the records history** | [`record-history-check-cpu`](design-record-history-check-cpu.md) | darn · light | T1 |  | 1h<br>13m | loom |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The dobby logs a kept landed pair as removed and retries it** | [`teardown-logs-kept-pair-removed`](design-teardown-logs-kept-pair-removed.md) | darn · speed | T25 |  | 1h<br>13m | dobby |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Gate wall time is one package long: cut fabricengine tests serial tail** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | darn · light | T28<br>T8<br>T22 |  | 1d<br>2m | gate, fabric |
| T18 | **Make a dobby tick judge only the runs that changed** | [`dobby-tick-judges-all-runs`](design-dobby-tick-judges-all-runs.md) | darn | T25<br>T15 |  | 1h<br>10m | dobby |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Draw the overview without judging the runs a second time** | [`overview-repeats-dobby-work`](design-overview-repeats-dobby-work.md) | darn | T25<br>T18 |  | 1h<br>10m | batten |
