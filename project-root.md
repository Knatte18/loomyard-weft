# P0 Root: entries under no project

Rendered 2026-12-19 19:53 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **An account keeps a stale five-hour reading after its plan dropped the window**<br>• lym claude account show still lists a five-hour reading for B from 2026-12-10, marked stale, though B plan has no five-hour window now | [`stale-five-hour-window-shown`](design-stale-five-hour-window-shown.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 10m<br>10m | shuttle, claude |
| T7 | **Fold lym wait-only processes and heap-profile each long-lived kind**<br>• Fold the processes that only wait for another into the ones they wait on, load only what each verb needs, and measure every long-lived kind before and after | [`lym-wait-process-fold`](design-lym-wait-process-fold.md) | darn | Code-Burler-Fix | neve | `A [1]` | 57m<br>57m | loom, shed, gate |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Measure the grown heap of waiting loom step, dobby and pusher once installed**<br>• Live after figures of the processes whose heap grows while they wait | [`wait-process-live-after-figures`](design-wait-process-live-after-figures.md) | darn · research | T7 |  |  | 30m<br>29m | loom, shed, gate |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | T10 |  |  | 5h<br>1h | gate, farm |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A landing notice waits for the batched dobby report instead of reaching the orch at once**<br>• testtiming-redundancy-memory landed at 19:06 on 2026-12-19; its notice reached the orch only in a batched dobby report about 40 minutes later | [`land-notice-missing-on-landing`](design-land-notice-missing-on-landing.md) | darn · light | T5 |  |  | 1h<br>6m | dobby, creel |
| T6 | **Cost gate halts a run on baselines set by landings the branch lacks** | [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md) | darn · solid | T21 |  |  | 1h<br>1h | gate, loom |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Steps to measure first-restore sent bytes per sandbox hub against session_bytes | [`cold-restore-measure`](design-cold-restore-measure.md) |  | 2h<br>2h | shuttle |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decisions from the Go test package cost ranking**<br>• Pilot internal/ideengine; decide on hubforge and the non-git heavy packages | [`test-cut-rank-by-cost-decisions`](design-test-cut-rank-by-cost-decisions.md) | T13 |  | 2m<br>2m |  |
