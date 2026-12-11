# Board

Rendered 2026-12-11 09:57 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **6** | **A** | **auto** | `6` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Node and TypeScript hubs](project-typescript-hubs.md) (3)

`typescript-hubs` · Age 49m · Owner `neve`

lym supports hubs whose repository is Node and TypeScript: gate, farm, worktrees, skills and setup.

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A new TypeScript hub needs its gate, lens and farm config typed by hand** | [`hub-language-setup-by-hand`](design-hub-language-setup-by-hand.md) | darn · solid | T1 |  |  | 2h<br>46m | config, gate |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Run a TypeScript hub's vitest tiers on the farm** | [`ts-farm-node-toolchain`](design-ts-farm-node-toolchain.md) |  | 2h<br>37m | gate, farm |
| E8 |  | **No TypeScript comment, testing or build skills for agent sessions** | [`ts-language-skills-missing`](design-ts-language-skills-missing.md) |  | 2h<br>49m | shuttle |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (11)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Detect a _tenter/ change at the Bolt pull** | [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md) | darn · solid | landing · Finalize | neve | `A [1]` | 13h<br>1h | fabric, shuttle, config |
| T6 | **Close the reed launch-script window tented sessions can rewrite** | [`reed-replay-rewr-followup-f23a98`](design-reed-replay-rewr-followup-f23a98.md) | darn · solid | landing · Finalize | neve | `A [1]` | 57m<br>46m | reed, shuttle |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Route the verbs that need reed's tmux server through a lym daemon outside the tent** | [`tmux-verbs-outside-tent`](design-tmux-verbs-outside-tent.md) | motif |  | 1 |  | 1m<br>1m | reed, shuttle, creel |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Admit per-worktree state a confined session must not reach in PATTERN-lym-files** | [`pattern-lym-files-confined-state`](design-pattern-lym-files-confined-state.md) | darn · light | T6 |  |  | 13m<br>1m | reed |
| T7 | **Probe write grants beneath guarded directories** | [`tent-policy-prob-followup-5959d9`](design-tent-policy-prob-followup-5959d9.md) | darn · solid | T1 |  |  | 2h<br>46m | shuttle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Build tenter into the lym binary, used only around agent launch** | [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md) | darn · solid | T1<br>T7<br>T6 |  |  | 16h<br>46m | shuttle, cli |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Fill every tenter placeholder, give each session its TMPDIR, and refuse a tent that can write lym's per-user state** | [`tenter-placeholders-state-probe`](design-tenter-placeholders-state-probe.md) | darn · solid | T1<br>T6<br>T7<br>T8 |  |  | 1m<br>1m | shuttle |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Restart a tented session whose Claude token expired, renewing the login outside the tent** | [`tented-token-expiry-restart`](design-tented-token-expiry-restart.md) | darn · solid | T10<br>T8 |  |  | 1m<br>1m | shuttle, claude |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | E1 |  | 4d<br>1h | shed, creel, slack, farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) |  | 3d<br>1h | shuttle, claude |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  | 14h<br>14h | config |

## [P0 Root: entries under no project](project-root.md) (8)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) | darn · research | starting · Worktree-Create | neve |  | 17h<br>1m |  |
| T5 | **A task that asks its writer to wire a sandbox hub is refused at the clone** | [`trial-writer-cannot-wire-hub`](design-trial-writer-cannot-wire-hub.md) | darn · light | starting · Worktree-Create | neve |  | 2h<br>1m | fabric, loom |
| T12 | **Bug hunt: fabric, the board and pushes** | [`bug-hunt-fabric`](design-bug-hunt-fabric.md) | darn · research | Darn-Write | neve | `A [1]` | 1m<br>1m | fabric, board |
| T13 | **Bug hunt: the run engine** | [`bug-hunt-runs`](design-bug-hunt-runs.md) | darn · research | starting · Worktree-Create | neve |  | 1m<br>1m | batten, loom, shed |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Bug hunt: sessions, mail and the dobby** | [`bug-hunt-sessions`](design-bug-hunt-sessions.md) | darn · research |  | 2 |  | 1m<br>1m | reed, shuttle, creel, dobby |
| T15 | **Bug hunt: the gate and the farm** | [`bug-hunt-gate`](design-bug-hunt-gate.md) | darn · research |  | 3 |  | 1m<br>1m | gate, farm |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>1d | gate |
