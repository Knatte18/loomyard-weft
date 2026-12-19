# P0 Root: entries under no project

Rendered 2026-12-19 18:43 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **12** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Make every long-lived lym process a lightweight CLI process**<br>• lym held about 10 GB on Neve with 12 runs; a CLI with no graphics should hold a few MB per waiting process | [`lym-idle-process-memory`](design-lym-idle-process-memory.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 52m<br>51m | loom, shed, dobby, creel, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | T10 |  |  | 3h<br>3h | gate, farm |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **No landing notice reached the orch when a task landed**<br>• testtiming-redundancy-memory landed as dea5cc256 at 19:06 on 2026-12-19 with land_notice on, and the orch got no notice | [`land-notice-missing-on-landing`](design-land-notice-missing-on-landing.md) | darn · light | T5<br>T8 |  |  | 10m<br>10m | dobby, creel |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Release gate deadlocks under gate_host farm after every landing**<br>• The deploy release gate waits for the farm, and the farm refuses this hub until a newer signed release reaches it | [`release-gate-farm-deadlock`](design-release-gate-farm-deadlock.md) | darn |  |  |  | 0m<br>0m | gate, farm |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Steps to measure first-restore sent bytes per sandbox hub against session_bytes | [`cold-restore-measure`](design-cold-restore-measure.md) |  | 1h<br>1h | shuttle |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |
