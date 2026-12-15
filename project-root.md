# P0 Root: entries under no project

Rendered 2026-12-15 17:50 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **lint-pattern headroom check fails a parent merge that gate test passes** | [`lint-pattern-headroom-merge-base`](design-lint-pattern-headroom-merge-base.md) | darn · light | starting · Worktree-Create | neve |  | 2m<br>1m | pattern, gate, landing, loom |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Card gate can name a package its own card deletes; weaver stops after long attempts** | [`card-gate-names-deleted-package`](design-card-gate-names-deleted-package.md) | darn · light |  | 1 |  | 2m<br>1m | loom, webster, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **loom insert-card and remove-card edits are refused by validate-plan** | [`insert-card-validate-plan-clash`](design-insert-card-validate-plan-clash.md) | darn · light | T12 |  |  | 2m<br>0m | loom, parsers |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Fake farm end reads have no deadline; a hung row costs the 20 minute test timeout** | [`fake-farm-end-read-deadline`](design-fake-farm-end-read-deadline.md) | darn · light | T8 |  |  | 2m<br>0m | farm, testkit, gate |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Tented agent gate call and rm guard refused under the tent policy** | [`tent-gate-refused-account-grant`](design-tent-gate-refused-account-grant.md) | darn · solid | T6<br>T8<br>T9 |  |  | 26m<br>22m | gate, shuttle |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **An EXTERNAL creel inject reaches an orch with no sender stamp and reads as the operator's typing** | [`creel-inject-external-no-stamp`](design-creel-inject-external-no-stamp.md) | darn · light | T10 |  |  | 3h<br>2h | creel, orch |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A live darn session is read as dead (process-gone), so creel delivers it no mail** | [`darn-live-session-read-dead`](design-darn-live-session-read-dead.md) | darn · light | T10<br>T2 |  |  | 3h<br>2h | tender, creel, darn, loom, reed |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **lym reed attach --help boots the session instead of printing help** | [`reed-attach-help-boots`](design-reed-attach-help-boots.md) | darn · light | T5 |  |  | 22m<br>22m | reed |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Second lyt trial: steps 4 to 7 of the tenter area trial** | [`area-trial-lyt-steps-4-7`](design-area-trial-lyt-steps-4-7.md) | T3 |  | 26m<br>26m | shuttle, gate |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 9d<br>9h | codex, shuttle |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | T3 |  | 2d<br>22m | shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Review any remote branch, PR or not, in its own pair and session** | [`review-branch-own-session`](design-review-branch-own-session.md) |  | 1h<br>1h | fabric, reed, shuttle |
