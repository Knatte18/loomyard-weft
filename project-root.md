# P0 Root: entries under no project

Rendered 2026-12-15 15:31 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md)<br>[Sketch](decision-lym-peer-mesh.md) | raddle | Raddle-Write | neve | `B [2]` | 1d<br>3m | farm, creel |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Keep the real Claude login outside tented sessions**<br>• Adopt tenter login injection: stand-in credentials in the session, real login read by the route | [`tent-login-outside-session`](design-tent-login-outside-session.md) | darn · solid |  | 1 |  | 2h<br>1h | fabric |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **An EXTERNAL creel inject reaches an orch with no sender stamp and reads as the operator's typing** | [`creel-inject-external-no-stamp`](design-creel-inject-external-no-stamp.md) | darn · light | T3<br>T4 |  |  | 44m<br>43m | creel, orch |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A live darn session is read as dead (process-gone), so creel delivers it no mail** | [`darn-live-session-read-dead`](design-darn-live-session-read-dead.md) | darn · light | T3<br>T4<br>T2 |  |  | 44m<br>42m | tender, creel, darn, loom, reed |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 9d<br>6h | codex, shuttle |
| E2 |  | **Move the tenter dependency from a main-commit pseudo-version to the v0.8.0 tag**<br>• tent-drop-bolt-git-grants pins tenter to commit 37bce16 by pseudo-version; once tenter tags v0.8.0, go.mod moves to the tag. | [`tenter-pin-v080-tag`](design-tenter-pin-v080-tag.md) |  |  | 23m<br>23m | fabric |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | T3 |  | 2d<br>1d | shuttle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T11 | **Tent: drop the Bolt git write grants once every records write goes through the broker** | [`tent-drop-bolt-git-grants`](design-tent-drop-bolt-git-grants.md) |  | 8h<br>8h | fabric |
