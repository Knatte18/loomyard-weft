# P0 Root: entries under no project

Rendered 2026-12-19 20:17 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **An account keeps a stale five-hour reading after its plan dropped the window**<br>• lym claude account show still lists a five-hour reading for B from 2026-12-10, marked stale, though B plan has no five-hour window now | [`stale-five-hour-window-shown`](design-stale-five-hour-window-shown.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 34m<br>33m | shuttle, claude |
| T8 | **Measure the grown heap of waiting loom step, dobby and pusher once installed**<br>• Live after figures of the processes whose heap grows while they wait | [`wait-process-live-after-figures`](design-wait-process-live-after-figures.md) | darn · research | Darn-Write | neve | `B [2]` | 53m<br>52m | loom, shed, gate |
| T20 | **Measure a cold restore sent bytes per language from lym, with no operator step**<br>• Build a measurement of a cold restore sent bytes inside a tent of its own, run it per language and propose session_bytes | [`cold-restore-bytes-in-lym`](design-cold-restore-bytes-in-lym.md) | darn · solid | Darn-Write | neve | `A [1]` | 3h<br>17m | shuttle, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | T10 |  |  | 5h<br>1h | gate, farm |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A landing notice waits for the batched dobby report instead of reaching the orch at once**<br>• testtiming-redundancy-memory landed at 19:06 on 2026-12-19; its notice reached the orch only in a batched dobby report about 40 minutes later | [`land-notice-missing-on-landing`](design-land-notice-missing-on-landing.md) | darn · light | T5 |  |  | 1h<br>30m | dobby, creel |
| T6 | **Cost gate halts a run on baselines set by landings the branch lacks** | [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md) | darn · solid | T21 |  |  | 1h<br>1h | gate, loom |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Farm gate calls are refused while a landing's release is on its way to the farm** | [`farm-refuses-during-deploy-gap`](design-farm-refuses-during-deploy-gap.md) | darn · solid | T10<br>T21<br>T8 |  |  | 1m<br>0m | gate, farm, deploy |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Operator step for test-cut-gate-report, asked in question #10332** | [`step-test-cut-gate-repo-f9c01ed5`](design-step-test-cut-gate-repo-f9c01ed5.md) |  | 11m<br>11m |  |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |
