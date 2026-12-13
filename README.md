# Board

Rendered 2026-12-13 11:44 UTC; every age below is as of then.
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
| Re-login | `A [1]` 17d 8h left, until Dec 30 19:48 UTC; `B [2]` 14d 21h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (6)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Route every reed call a tented lym verb makes through creel's strand broker** | [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md)<br>[Sketch](decision-tented-verbs-via-broker.md) | arras · solid | Code-Burler-Fix | neve | `A [1]` | 1d<br>1d | shuttle, creel, loom, webster, shed, arbiter, burler, gate, weaver, batten, reed, orch, docs, pattern |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Check the farm socket peer's worktree and render its tier commands in the listener**<br>• the listener trusts a lease request's worktree label and relays the caller's own command lines | [`farm-socket-peer-checks`](design-farm-socket-peer-checks.md) | darn · light | T9 |  |  | 1d<br>1d | farm, gate |
| T6 | **Run lym's host git in a worktree only while tenter has frozen the tented start** | [`git-under-tent-freeze`](design-git-under-tent-freeze.md) | darn · solid | T9<br>T7 |  |  | 1d<br>7m | git, shuttle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Inline reed builders a tented verb may still reach** | [`tented-reed-builders-unrouted`](design-tented-reed-builders-unrouted.md) | darn · solid | T9<br>T1 |  |  | 1d<br>6m | reed, shuttle, loom, orch, batten, tender, slack, cwd |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-11: runs once everything for tenter and the area in lym is in place<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T9 |  | 6d<br>1d | shed, creel, slack, farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 1d<br>1d | codex, shuttle |

## [P0 Root: entries under no project](project-root.md) (8)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 1d<br>1d | reed |
| T7 | **Fold the board branch's history daily from the prime dobby, verified and pushed leased** | [`bolt-squash-daily`](design-bolt-squash-daily.md)<br>[Sketch](decision-bolt-squash-daily.md) | arras · solid | landing · Finalize | neve | `A [1]` | 1d<br>1d | fabric, git, dobby, pattern, docs |
| T11 | **A long-lived pusher keeps its lock but stops pushing after the machine wakes** | [`pusher-hangs-after-wake`](design-pusher-hangs-after-wake.md) | darn · solid | Darn-Write | neve | `A [1]` | 1m<br>1m | landing, fabric, board |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Getting started omits the plugin install and two setup refusals**<br>• update-plugins.sh only refreshes installed plugins and also refuses a HEAD not on origin/main; a non-empty records repository needs --force-bootstrap | [`getting-started-setup-gaps`](design-getting-started-setup-gaps.md) | darn · docs |  | 1 |  | 11m<br>6m | docs |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **The piecer writes a verdict its reader cannot parse as YAML** | [`piecer-verdict-yaml-unread`](design-piecer-verdict-yaml-unread.md) | darn · solid | T9<br>T7 |  |  | 1d<br>1d | dobby, batten |
| T4 | **Expire the archive/ tags of weft on origin** | [`weft-archive-tag-expiry`](design-weft-archive-tag-expiry.md) | motif · light | T9<br>T7 |  |  | 1d<br>21m | fabric, pattern |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>5d | codex, claude |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Weigh lym report's loss of folded board history before turning on fabric.bolt_squash** | [`bolt-squash-dail-followup-fedcc1`](design-bolt-squash-dail-followup-fedcc1.md) |  | 13m<br>13m | fabric, docs |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **Bring the README up to the tool as it stands** | [`readme-current`](design-readme-current.md) |  | 17m<br>17m | docs |
