# P0 Root: entries under no project

Rendered 2026-12-19 16:56 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **12** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Measure a cold restore's sent bytes against session_bytes in each sandbox hub under mode: log | [`cold-restore-sent-bytes`](design-cold-restore-sent-bytes.md) | darn | halted · Darn-Write | neve | `A [1]` | 21h<br>6h | shuttle |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | T8<br>T10 |  |  | 2h<br>2h | gate, farm |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Operator step for cold-restore-sent-bytes, asked in question #10157** | [`step-cold-restore-sent-32a623a0`](design-step-cold-restore-sent-32a623a0.md) |  | 33m<br>33m |  |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Steps to measure first-restore sent bytes per sandbox hub against session_bytes | [`cold-restore-measure`](design-cold-restore-measure.md) |  | 0m<br>0m | shuttle |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |
