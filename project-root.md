# P0 Root: entries under no project

Rendered 2026-12-15 11:32 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Tent: drop the Bolt git write grants once every records write goes through the broker** | [`tent-drop-bolt-git-grants`](design-tent-drop-bolt-git-grants.md) | darn · light | Darn-Write | neve | `B [2]` | 4h<br>4h | fabric |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Give TestReview_RealGitHub a fixture PR no lyt run owns**<br>• The test reads lym-test PR #2, whose branch belongs to a lyt run; cancelling that run closed the PR and failed the gate | [`prreview-fixture-own-branch`](design-prreview-fixture-own-branch.md) | darn · light |  | 1 |  | 45m<br>44m | gate, testkit |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 9d<br>2h | codex, shuttle |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | T3 |  | 1d<br>1d | shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 1d<br>4h | farm, creel |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Drop Parent-Align from arras and tapestry, with a guard pass on Weave**<br>• Parent-Align only moves Finalize conflicts earlier; its catches are guard breaches Weave never runs | [`arras-drop-parent-align`](design-arras-drop-parent-align.md) |  | 2h<br>50m | loom, gate, landing |
