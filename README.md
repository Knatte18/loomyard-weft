# Board

Rendered 2026-12-16 15:32 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 14d 4h left, until Dec 30 19:48 UTC; `B [2]` 11d 18h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (4)

[`peer-machines`](design-peer-machines.md) · Age 23h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Peer logins over SSH: lym farm entry, the peer setup script, the lym peer link relay and one listener connection per peer** | [`peer-ssh-entry-link`](design-peer-ssh-entry-link.md)<br>[Sketch](decision-peer-ssh-entry-link.md) | arras · solid | landing · Finalize | neve | `B [2]` | 23h<br>6h | farm, gate, testkit, pattern |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Placement across connected peers, and keep-off by language row** | [`peer-placement-keep-off`](design-peer-placement-keep-off.md)<br>[Sketch](decision-peer-placement-keep-off.md) | darn · light | T8 |  |  | 23h<br>23h | farm, gate, process |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **The serving machine's peer runs in lym farm watch and the hub view, releases over every peer link, and the docs** | [`peer-watch-release-docs`](design-peer-watch-release-docs.md)<br>[Sketch](decision-peer-watch-release-docs.md) | darn · light | T9 |  |  | 23h<br>23h | farm, cwd, docs, heddle |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | T10 |  | 7h<br>7h | farm, gate |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (6)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Restart a tenting hub's orch** | [`tented-orch-restart-refused`](design-tented-orch-restart-refused.md) | darn · light | starting · Worktree-Create | neve |  | 3h<br>3h | orch, shuttle |
| T3 | **Take up a run the hub restart cut** | [`restart-cut-run-not-resumed`](design-restart-cut-run-not-resumed.md) | darn · light | starting · Worktree-Create | neve |  | 3h<br>2h | dobby, batten |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **A tented gate call on a tier subdir ran no test** | [`tented-gate-subdir-no-test`](design-tented-gate-subdir-no-test.md) | darn · light |  | 1 |  | 3h<br>3h | gate |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Stop the bashrc warning in a tent** | [`tent-bashrc-denied`](design-tent-bashrc-denied.md) | darn · light | T2 |  |  | 3h<br>2h | shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) |  | 3d<br>8h | shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide on the findings of the second lyt trial** | [`area-trial-lyt-6ae2d1-decisions`](design-area-trial-lyt-6ae2d1-decisions.md) |  | 3h<br>3h |  |

## [P0 Root: entries under no project](project-root.md) (12)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Cut creelcli tests to few broad flows within budget**<br>• Restructure internal/creelcli tests into fewer, broader tests, the tented smoke rigs as one flow on one hub, within the 60 s budget | [`creelcli-tests-broad`](design-creelcli-tests-broad.md) | darn · solid | Drift-Verify | neve | `B [2]` | 1h<br>1h | creel |
| T7 | **PATTERN.md must lie at the anchor, not in the repository root** | [`pattern-at-anchor`](design-pattern-at-anchor.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 1h<br>1h | webster, burler, loom |
| T11 | **Keep a config write off the records push lock** | [`config-write-push-lock-wait`](design-config-write-push-lock-wait.md) | darn · light | starting · Worktree-Create | neve |  | 3h<br>3h | config |

### Ready (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Make the code rubric hold comments to scribe** | [`code-rubric-comments-scribe`](design-code-rubric-comments-scribe.md) | darn · light |  | 3 |  | 2h<br>1h | stencil, burler |
| T14 | **Make fabric cleanup --remote list origin-only weft branches and count squash-merged branches as landed** | [`cleanup-remote-weft-only`](design-cleanup-remote-weft-only.md) | darn · solid |  | 2 |  | 2h<br>2h | fabric |
| T17 | **Weave verify halt says a verify fixer takes the failure after the fixer ladder is spent** | [`weaver-spent-ladder-stop-reason`](design-weaver-spent-ladder-stop-reason.md) | darn · light |  | 4 |  | 1h<br>1h | weaver |

### Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Fake farm end reads have no deadline; a hung row costs the 20 minute test timeout** | [`fake-farm-end-read-deadline`](design-fake-farm-end-read-deadline.md) | darn · light | T8 |  |  | 21h<br>21h | farm, testkit, gate |
| T6 | **Say when adopt leaves a self-driven beam without its orch**<br>• Making a self-driven beam from an orch session takes create, adopt and beam start, and no verb says the orch stays down | [`self-driven-beam-orch-down`](design-self-driven-beam-orch-down.md) | darn · light | T2 |  |  | 1h<br>1h | orch |
| T16 | **Keep the host wait from stalling every run under the remote-refs lock** | [`ls-remote-hang-holds-refs-lock`](design-ls-remote-hang-holds-refs-lock.md) | darn · solid | T3<br>T14 |  |  | 2h<br>1h | fabric, batten, git |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Format after the gate passes, and remove unused C# imports in the same place** | [`format-after-gate-csharp-imports`](design-format-after-gate-csharp-imports.md) | darn · light | T8<br>T9<br>T1<br>T12 |  |  | 2h<br>2h | gate, dotnet |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **PATTERN.local.md rendered by heddle beside PATTERN.md**<br>• Read PATTERN.md and a heddle-rendered, git-excluded PATTERN.local.md at the anchor, so a repository chooses committed or local rules | [`pattern-local-heddle`](design-pattern-local-heddle.md) | T7 |  | 1h<br>1h | pattern, heddle |
