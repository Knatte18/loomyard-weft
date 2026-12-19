# P0 Root: entries under no project

Rendered 2026-12-19 17:58 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **12** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A landing during another landing's deploy fails that deploy**<br>• Release step compares the installed revision with a HEAD a concurrent landing moved | [`deploy-race-two-landings`](design-deploy-race-two-landings.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 54m<br>54m | deploy, landing |
| T6 | **Bound testtiming -redundancy memory and run it capped, one at a time**<br>• testtiming -redundancy grew to 6.8 GB on loomcli, filled the swap of Neve and hung the machine | [`testtiming-redundancy-memory`](design-testtiming-redundancy-memory.md) | darn · speed | landing · Finalize | neve | `B [2]` | 14m<br>12m | tools, gate |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Make every long-lived lym process a lightweight CLI process**<br>• lym held about 10 GB on Neve with 12 runs; a CLI with no graphics should hold a few MB per waiting process | [`lym-idle-process-memory`](design-lym-idle-process-memory.md) | darn · solid |  | 1 |  | 8m<br>6m | loom, shed, dobby, creel, gate |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Run testtiming -redundancy in a memory-capped scope on any machine**<br>• The full fix after the quick fix: the testtiming parent runs under a memory cap, on Neve and on a farm host alike | [`testtiming-redundancy-capped`](design-testtiming-redundancy-capped.md) | darn · solid | T6 |  |  | 11m<br>11m | tools, gate |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | T10 |  |  | 3h<br>3h | gate, farm |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Steps to measure first-restore sent bytes per sandbox hub against session_bytes | [`cold-restore-measure`](design-cold-restore-measure.md) |  | 1h<br>1h | shuttle |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |
