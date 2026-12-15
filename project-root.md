# P0 Root: entries under no project

Rendered 2026-12-15 11:09 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Drop Parent-Align from arras and tapestry, with a guard pass on Weave**<br>• Parent-Align only moves Finalize conflicts earlier; its catches are guard breaches Weave never runs | [`arras-drop-parent-align`](design-arras-drop-parent-align.md) | darn · solid | Darn-Write | neve | `B [2]` | 1h<br>27m | loom, gate, landing |
| T11 | **Tent: drop the Bolt git write grants once every records write goes through the broker** | [`tent-drop-bolt-git-grants`](design-tent-drop-bolt-git-grants.md) | darn · light | Darn-Write | neve | `B [2]` | 3h<br>3h | fabric |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Give TestReview_RealGitHub a fixture PR no lyt run owns**<br>• The test reads lym-test PR #2, whose branch belongs to a lyt run; cancelling that run closed the PR and failed the gate | [`prreview-fixture-own-branch`](design-prreview-fixture-own-branch.md) | darn · light | T1 |  |  | 22m<br>22m | gate, testkit |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **Ship two rules: a research note runs as a task, and every-hub rules go into shipped lym**<br>• A research note becomes a research or driver task, never done by hand; an operator rule for every hub goes into the shipped lym text | [`shipped-research-and-hub-rules`](design-shipped-research-and-hub-rules.md) | darn · speed |  |  |  | 0m<br>0m | heddle, board |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 8d<br>2h | codex, shuttle |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | T3 |  | 1d<br>1d | shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 1d<br>4h | farm, creel |
