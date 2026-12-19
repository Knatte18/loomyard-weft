# P0 Root: entries under no project

Rendered 2026-12-19 13:41 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Carry an in-process pass's gate to its board sync, records push, owner pull and registration**<br>• A pause still lets a few network calls of a pass the dobby runs in process go out unheld and unmarked | [`dobby-pass-gate-remaining-calls`](design-dobby-pass-gate-remaining-calls.md) | darn · solid | halted · Code-Burler-Fix | neve | `B [2]` | 4h<br>4h | dobby, tender, batten, board, landing |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Carry an in-process pass's gate to its Land pull, review fetch, bench archive pushes and gone-pair reconcile** | [`dobby-pass-pause-followup-ed4690`](design-dobby-pass-pause-followup-ed4690.md) | darn · solid | T2 |  |  | 3h<br>3h | dobby, batten, landing |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Measure a cold restore's sent bytes against session_bytes in each sandbox hub under mode: log | [`cold-restore-sent-bytes`](design-cold-restore-sent-bytes.md) | darn | T6 |  |  | 17h<br>2h | shuttle |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Accept or prevent a list in the relay answerer verdict string field** | [`answerer-verdict-seq-field`](design-answerer-verdict-seq-field.md) | darn · light | T2<br>T18<br>T5 |  |  | 24m<br>23m | creel, dobby |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |
