# Board

Rendered 2026-12-13 12:59 UTC; every age below is as of then.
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
| Re-login | `A [1]` 17d 6h left, until Dec 30 19:48 UTC; `B [2]` 14d 20h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (10)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Check the farm socket peer's worktree and render its tier commands in the listener**<br>• the listener trusts a lease request's worktree label and relays the caller's own command lines | [`farm-socket-peer-checks`](design-farm-socket-peer-checks.md) | darn · light | landing · Finalize | neve | `A [1]` | 1d<br>1d | farm, gate |
| T6 | **Run lym's host git in a worktree only while tenter has frozen the tented start** | [`git-under-tent-freeze`](design-git-under-tent-freeze.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 1d<br>1h | git, shuttle |
| T10 | **Inline reed builders a tented verb may still reach** | [`tented-reed-builders-unrouted`](design-tented-reed-builders-unrouted.md) | darn · solid | Darn-Write | neve | `A [1]` | 1d<br>1h | reed, shuttle, loom, orch, batten, tender, slack, cwd |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Remove the closed area and the lym area verb from the code** | [`remove-closed-area`](design-remove-closed-area.md) | darn · solid | T10 |  |  | 50m<br>50m | config, slack, shuttle, claude, docs, pattern |
| T7 | **Agents never write files that editors or direnv run on open** | [`agents-never-write-autorun-files`](design-agents-never-write-autorun-files.md) | darn · light | T6 |  |  | 1h<br>32m | shuttle, batten, ide |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-11: runs once everything for tenter and the area in lym is in place<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 6d<br>1d | shed, creel, slack, farm |

### Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  |  | 1d<br>1d | codex, shuttle |
| E2 |  | **Run quarry's delta git through lym's git exec core** | [`git-under-tent-f-followup-1aebb4`](design-git-under-tent-f-followup-1aebb4.md) |  |  | 1m<br>1m | git |
| E4 |  | **Route tented git writes through a git shim and the broker** | [`tent-git-writes-via-broker`](design-tent-git-writes-via-broker.md) | R2 |  | 36m<br>36m | shuttle, creel, fabric, git |
| E5 |  | **Run quarry delta git under the tent freeze**<br>• quarry runs its own git for the plan delta outside gitexec, so it is not frozen | [`quarry-delta-git-frozen`](design-quarry-delta-git-frozen.md) |  |  | 1m<br>1m | quarry, git |

## [P0 Root: entries under no project](project-root.md) (7)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 1d<br>1d | reed |
| T8 | **Let a hub turn the source format step off with gate.format** | [`gate-format-switch`](design-gate-format-switch.md) | darn · light | landing · Finalize | neve | `A [1]` | 22m<br>22m | gate, config, docs |
| T9 | **A queued session command is resent and runs twice**<br>• Shuttle reads a /compact queued behind a running turn as taken for a prompt, and creel resends it | [`queued-compact-resent`](design-queued-compact-resent.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 15m<br>14m | shuttle, creel, claude |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Expire the archive/ tags of weft on origin** | [`weft-archive-tag-expiry`](design-weft-archive-tag-expiry.md)<br>[Sketch](decision-weft-archive-tag-expiry.md) | raddle |  | 1 |  | 1d<br>0m | fabric, pattern |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>5d | codex, claude |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Capture the goroutine stacks of a stalled pusher before the takeover ends it** | [`pusher-stall-stack-capture`](design-pusher-stall-stack-capture.md) |  | 45m<br>45m | board, fabric |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Weigh lym report's loss of folded board history before turning on fabric.bolt_squash** | [`bolt-squash-dail-followup-fedcc1`](design-bolt-squash-dail-followup-fedcc1.md) |  | 1h<br>1h | fabric, docs |
