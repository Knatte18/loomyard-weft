# Board

Rendered 2026-12-08 09:55 UTC; every age below is as of then.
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

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 11d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Remove lym Landlock code before taking tenter in**<br>• Remove every Landlock and seccomp part from lym; keep the area config, grants and supervisor; area start refuses until lym calls tenter. | [`area-to-tenter`](design-area-to-tenter.md) | darn · solid | starting · Worktree-Create | neve |  | 16h<br>17m | reed, config, cleanup |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | E2 |  | 1d<br>17m | shed, creel, slack, farm |

### Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **lym calls tenter for the area confinement**<br>• Add tenter at its tagged version, hand it lym full grant list at every start, and keep the list where the area cannot write it. | [`lym-calls-tenter`](design-lym-calls-tenter.md) | T10 |  | 17m<br>17m | reed, config |

## [P0 Root: entries under no project](project-root.md) (12)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Drift judge guard blames the judge for config changes it did not make**<br>• The drift judge guard halts on config changes made outside the judge or by lym reconcile, with no way to accept them. | [`drift-judge-guard-attribution`](design-drift-judge-guard-attribution.md) | darn · solid | Code-Bouncer | neve | `A [1]` | 24m<br>22m | drift, reconcile, config |
| T2 | **Dobby reports runs a live batten driver handles as failing or stuck**<br>• The prime dobby drives beam members and counts live-driver refusals as failures; run watch forwards stops the driver retries itself. | [`dobby-live-driver-noise`](design-dobby-live-driver-noise.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 23m<br>22m | dobby, batten, orch |

### Ready (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **A darn run with an empty diff ends done and loses a report kept only in its change description** | [`empty-diff-run-loses-report`](design-empty-diff-run-loses-report.md) | darn · light |  | 1 |  | 23m<br>23m | darn, landing |
| T5 | **Arbiter holds a decision escalation the parent has already settled** | [`parent-overrides-arbiter-hold`](design-parent-overrides-arbiter-hold.md) | darn · light |  | 2 |  | 24m<br>24m | arbiter, loom |
| T6 | **Raddle splits a Sketch into too many, too small tasks** | [`raddle-fewer-larger-tasks`](design-raddle-fewer-larger-tasks.md) | darn · light |  | 3 |  | 24m<br>24m | stencil, shed |
| T7 | **Landing queue: a run reaching Finalize seconds after the lock holder starts gating never joins its batch** | [`landing-batch-late-arrival`](design-landing-batch-late-arrival.md) | darn · solid |  | 4 |  | 23m<br>23m | landing |
| T9 | **Autonomy sends one late, batched draft offer instead of one per write**<br>• The autonomy module fires a draft-offer per board write at once; offer each draft once, after a quiet window, batched. | [`autonomy-draft-offer-calm`](design-autonomy-draft-offer-calm.md) | darn · light |  | 5 |  | 20m<br>20m | orch, dobby |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Finalize gate never narrows: a one-line change runs every landing tier whole** | [`finalize-gate-scales-with-change`](design-finalize-gate-scales-with-change.md) | darn · solid | T7 |  |  | 23m<br>22m | gate, landing, dotnet |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1d<br>17h | codex, claude |
| R3 |  | **Measure the lym process load once reed status bars are pushed** | [`reed-bar-load-after`](design-reed-bar-load-after.md) |  | 15h<br>13h |  |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym side of tenter network confinement: policy, alerts and the channels tenter cannot see**<br>• lym writes the network and env policy for each tenter start, watches tenter alerts, and closes exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E2 |  | 41m<br>17m | shuttle, claude |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  |  | 14h<br>14h | gate |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T3 | **loom decision add: a --decision that opens with a code fence breaks the record's section check** | [`decision-add-leading-fence`](design-decision-add-leading-fence.md) |  | 24m<br>24m | loom, parsers |
