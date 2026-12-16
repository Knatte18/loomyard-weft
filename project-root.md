# P0 Root: entries under no project

Rendered 2026-12-16 11:47 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Review an existing branch as a sampler task in its own pair**<br>• A task names an origin branch; its sampler run reviews it in its own session | [`review-branch-own-session`](design-review-branch-own-session.md) | darn · solid | landing · Finalize | neve | `B [2]` | 19h<br>2h | fabric, reed, shuttle |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Account ledger and hub account locks deadlock across processes**<br>• A loom step and a dobby take the ledger and accounts locks in opposite order | [`account-ledger-lock-order`](design-account-ledger-lock-order.md) | darn · light |  | 1 |  | 1h<br>1h | claude, dobby |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Fake farm end reads have no deadline; a hung row costs the 20 minute test timeout** | [`fake-farm-end-read-deadline`](design-fake-farm-end-read-deadline.md) | darn · light | T8 |  |  | 18h<br>17h | farm, testkit, gate |
| T6 | **Tear down a halted review's pair once its branch is gone** | [`review-branch-ow-followup-9b92b1`](design-review-branch-ow-followup-9b92b1.md) | darn · light | T2<br>T5 |  |  | 18m<br>14m | dobby, fabric |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 10d<br>1d | codex, shuttle |
| E2 |  | **Name the sampler land key once** | [`sampler-land-key-constant`](design-sampler-land-key-constant.md) | T2 |  | 1m<br>1m | loom |
