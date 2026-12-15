# P0 Root: entries under no project

Rendered 2026-12-15 17:27 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Bind an intake vetting to the comments the operator read** | [`intake-vet-binds-comments`](design-intake-vet-binds-comments.md) | darn · light | Darn-Write | neve | `A [1]` | 20m<br>3m | board, dobby |
| T14 | **A defer reply to a hard orch cycle is dropped without telling the orch**<br>• The orch believes a hard cycle is deferred until it times out | [`orch-refused-defer-silent`](design-orch-refused-defer-silent.md) | darn · light | Describe | neve | `A [1]` | 52m<br>51m |  |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **An EXTERNAL creel inject reaches an orch with no sender stamp and reads as the operator's typing** | [`creel-inject-external-no-stamp`](design-creel-inject-external-no-stamp.md) | darn · light | T10 |  |  | 2h<br>1h | creel, orch |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A live darn session is read as dead (process-gone), so creel delivers it no mail** | [`darn-live-session-read-dead`](design-darn-live-session-read-dead.md) | darn · light | T10<br>T2 |  |  | 2h<br>1h | tender, creel, darn, loom, reed |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Second lyt trial: steps 4 to 7 of the tenter area trial** | [`area-trial-lyt-steps-4-7`](design-area-trial-lyt-steps-4-7.md) | B2 |  | 4m<br>4m | shuttle, gate |

## Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Tented rm guard fails with bad interpreter, and git revert is refused** | [`tent-rm-guard-bad-interpreter`](design-tent-rm-guard-bad-interpreter.md) |  | 0m<br>0m | shuttle |
| B2 |  | **Tented agent gate call refused over its writable account grant** | [`tent-gate-refused-account-grant`](design-tent-gate-refused-account-grant.md) |  | 4m<br>4m | gate, shuttle |
| B3 |  | **lym reed attach --help boots the session instead of printing help** | [`reed-attach-help-boots`](design-reed-attach-help-boots.md) |  | 0m<br>0m | reed |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 9d<br>8h | codex, shuttle |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) |  | 2d<br>2d | shuttle |

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Review any remote branch, PR or not, in its own pair and session** | [`review-branch-own-session`](design-review-branch-own-session.md) |  | 41m<br>41m | fabric, reed, shuttle |
| F2 |  | **Decide on the lyt tenter trial: steps 4 to 7 and four faults**<br>• docs/research/area-trial-lyt.md: steps 4-7 not run, findings that ask for a decision | [`area-trial-lyt-decisions`](design-area-trial-lyt-decisions.md) |  | 16m<br>16m |  |
