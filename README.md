# Board

Rendered 2026-12-08 09:31 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **3** | **A** | **auto** | `6` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 11d · Owner `neve`

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | E3 |  | 1d<br>51m | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (15)

Owner `neve`

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1d<br>17h | codex, claude |
| R3 |  | **Measure the lym process load once reed status bars are pushed** | [`reed-bar-load-after`](design-reed-bar-load-after.md) |  | 14h<br>13h |  |

### Bugs (6)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Drift judge guard blames the judge for changes outside its work and offers no way to accept them** | [`drift-judge-guard-misattributes`](design-drift-judge-guard-misattributes.md) |  | 0m<br>0m | drift |
| B2 |  | **loom decision add: a --decision that opens with a code fence breaks the record's section check** | [`decision-add-leading-fence`](design-decision-add-leading-fence.md) |  | 0m<br>0m | loom, parsers |
| B3 |  | **Prime dobby also drives a beam's member runs and reports 'a batten driver already drives this run' every pass** | [`prime-dobby-drives-beam-members`](design-prime-dobby-drives-beam-members.md) |  | 0m<br>0m | dobby, batten |
| B4 |  | **A darn run with an empty diff ends done and loses a report kept only in its change description** | [`empty-diff-run-loses-report`](design-empty-diff-run-loses-report.md) |  | 0m<br>0m | darn, landing |
| B5 |  | **Run watch forwards a transient Worktree-Create failure the batten driver retries on its own** | [`run-watch-transient-wt-create`](design-run-watch-transient-wt-create.md) |  | 0m<br>0m | batten, orch |
| B6 |  | **Drift judge guard blocks a run on lym's own config reconcile after an upgrade** | [`drift-guard-config-reconcile`](design-drift-guard-config-reconcile.md) |  | 0m<br>0m | drift, reconcile, config |

### Enhancements (7)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym side of tenter network confinement: policy, alerts and the channels tenter cannot see**<br>• lym writes the network and env policy for each tenter start, watches tenter alerts, and closes exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E3 |  | 18m<br>1m | shuttle, claude |
| E2 |  | **Arbiter holds a decision escalation the parent has already settled** | [`parent-overrides-arbiter-hold`](design-parent-overrides-arbiter-hold.md) |  |  | 0m<br>0m | arbiter, loom |
| E3 |  | **Take the area kernel out of lym and call tenter** | [`area-to-tenter`](design-area-to-tenter.md) |  |  | 16h<br>45m | reed, config |
| E4 |  | **Raddle splits a Sketch into too many, too small tasks** | [`raddle-fewer-larger-tasks`](design-raddle-fewer-larger-tasks.md) |  |  | 0m<br>0m | stencil, shed |
| E5 |  | **Finalize gate never narrows: a one-line change runs every landing tier whole** | [`finalize-gate-scales-with-change`](design-finalize-gate-scales-with-change.md) |  |  | 0m<br>0m | gate, landing, dotnet |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  |  | 14h<br>14h | gate |
| E7 |  | **Landing queue: a run reaching Finalize seconds after the lock holder starts gating never joins its batch** | [`landing-batch-late-arrival`](design-landing-batch-late-arrival.md) |  |  | 0m<br>0m | landing |
