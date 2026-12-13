# Board

Rendered 2026-12-13 14:57 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 17d 4h left, until Dec 30 19:48 UTC; `B [2]` 14d 18h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (5)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Route tented git writes through a git shim and the broker** | [`tent-git-writes-via-broker`](design-tent-git-writes-via-broker.md) | motif | Discussion-Write | neve | `B [2]` | 2h<br>2m | shuttle, creel, fabric, git |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of agents under tenter on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 6d<br>2m | shed, creel, slack, farm |

### Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 2d<br>2d | codex, shuttle |
| E2 |  | **Run quarry delta git through gitexec and the tent freeze** | [`git-under-tent-f-followup-1aebb4`](design-git-under-tent-f-followup-1aebb4.md) |  | 2h<br>22m | git, quarry |
| E5 |  | **Hold the autorun files read-only in the agent policy once tenter has them** | [`autorun-files-read-only-policy`](design-autorun-files-read-only-policy.md) |  | 1h<br>1h |  |

## [P0 Root: entries under no project](project-root.md) (11)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Capture the goroutine stacks of a stalled pusher before the takeover ends it** | [`pusher-stall-stack-capture`](design-pusher-stall-stack-capture.md) | darn · light | Code-Bouncer | neve | `B [2]` | 2h<br>23m | board, fabric |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 1d<br>1d | reed |
| T4 | **Split lym report cost by role and model** | [`cost-report-role-model`](design-cost-report-role-model.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 5m<br>5m |  |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Sketch the hub view as static SVGs with the operator** | [`gui-sketches`](design-gui-sketches.md) | sampler |  |  |  | 1m<br>1m | board, docs |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>5d | codex, claude |

### Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Confirm LYM_STATE_HOME is still read now the area is gone** | [`state-home-after-area`](design-state-home-after-area.md) |  | 1m<br>1m | cwd |
| B2 |  | **Refuse a newly written deploy@ autonomy cell instead of accepting it silently** | [`deploy-cell-silent-accept`](design-deploy-cell-silent-accept.md) |  | 1m<br>1m | dobby, config |
| B3 |  | **Split the EndProcess bullet in PATTERN-child-processes.md** | [`child-processes-bullet`](design-child-processes-bullet.md) |  | 1m<br>1m | pattern |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Record each fork transcript apart in the session usage record** | [`usage-records-per-fork`](design-usage-records-per-fork.md) | T4 |  | 3m<br>3m |  |
| E4 |  | **Grant loomyard's tented agents the whole lyt hub** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 0m<br>0m | shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Let a hub's runs write its own sandbox hubs' config and board** | [`sandbox-hub-writes-from-runs`](design-sandbox-hub-writes-from-runs.md) |  | 0m<br>0m | board, config |
