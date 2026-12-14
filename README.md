# Board

Rendered 2026-12-14 10:54 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | _batch_ (default) | **bug,enhancement,research** | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 16d 8h left, until Dec 30 19:48 UTC; `B [2]` 13d 22h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (6)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Send a tented session's git writes through a git shim and a typed broker request** | [`tent-git-shim-broker`](design-tent-git-shim-broker.md)<br>[Sketch](decision-tent-git-shim-broker.md) | arras · solid | Code-Burler-Review | neve | `A [1]` | 18h<br>18h | shuttle, claude, creel, git, fabric, cwd, cli, pattern |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Let a tented session read the whole hub directory** | [`tent-prime-claude-settings-read`](design-tent-prime-claude-settings-read.md) | darn · light | T6 |  |  | 15h<br>3h | shuttle, claude |
| T7 | **Drop the tent's code-store write grants and refuse a tent that can still write it** | [`tent-git-grants-drop`](design-tent-git-grants-drop.md)<br>[Sketch](decision-tent-git-grants-drop.md) | darn · light | T6 |  |  | 18h<br>14h | shuttle, pattern |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of agents under tenter on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T2<br>T7 |  | 7d<br>1h | shed, creel, slack, farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 2d<br>2d | codex, shuttle |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **Run untented with tenting n/a on a machine without Landlock, and switch tenting in Reed** | [`tenting-na-without-landlock`](design-tenting-na-without-landlock.md) | T7 |  | 14h<br>14h | shuttle, reed |

## [P0 Root: entries under no project](project-root.md) (11)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Add a Rust language row that runs on this machine**<br>• Rust row, nextest JUnit counter and rustfmt, whole scope; farm and glyphs later | [`lang-rust-row`](design-lang-rust-row.md) | darn · solid | starting · Worktree-Create | neve |  | 0m<br>0m | gate, lenses, docs |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **fabric pull spins minutes in process after the Bolt rev-list, holding the board lock** | [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md) | darn · solid | T6 |  |  | 1h<br>1h | fabric, git, board |

### Operator steps (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Run lym reed retile on osl46 and check the panes tile**<br>• Trial 2 of the kwinplace session-bus proof, left out of its run. | [`kwinplace-retile-trial`](design-kwinplace-retile-trial.md) |  | 17h<br>17h | reed |
| U2 |  | **Copy and approve the host-git tenter policy for this hub** | [`hostgit-policy-approve`](design-hostgit-policy-approve.md) |  | 2h<br>2h | fabric |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>6d | codex, claude |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Send an intake-filed note to triage after the quiet period**<br>• A note the intake agent filed waited past triage_quiet_min with no line | [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md) |  | 5m<br>5m | board, orch |

### Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Show the farm state and its throttle toggle in the hub view** | [`hub-view-farm-state`](design-hub-view-farm-state.md) |  |  | 15h<br>15h | board, farm |
| E3 |  | **Drop the immediate triage cadence**<br>• batch with the quiet period covers what immediate gave | [`triage-drop-immediate`](design-triage-drop-immediate.md) |  |  | 0m<br>0m | dobby, config |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 19h<br>18h | shuttle |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Pick which harness gaps and which language the survey ranks to act on**<br>• Operator picks from the harness gap survey ranked gaps and language choice | [`harness-gap-survey-decisions`](design-harness-gap-survey-decisions.md) |  | 15h<br>0m |  |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 1h<br>1h | farm, creel |
