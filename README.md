# Board

Rendered 2026-12-11 10:08 UTC; every age below is as of then.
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

`typescript-hubs` · Age 1h · Owner `neve`

lym supports hubs whose repository is Node and TypeScript: gate, farm, worktrees, skills and setup.

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A new TypeScript hub needs its gate, lens and farm config typed by hand** | [`hub-language-setup-by-hand`](design-hub-language-setup-by-hand.md) | darn · solid |  | 2 |  | 2h<br>57m | config, gate |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Run a TypeScript hub's vitest tiers on the farm** | [`ts-farm-node-toolchain`](design-ts-farm-node-toolchain.md) |  | 2h<br>48m | gate, farm |
| E8 |  | **No TypeScript comment, testing or build skills for agent sessions** | [`ts-language-skills-missing`](design-ts-language-skills-missing.md) |  | 2h<br>1h | shuttle |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (10)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Route the verbs that need reed's tmux server through a lym daemon outside the tent** | [`tmux-verbs-outside-tent`](design-tmux-verbs-outside-tent.md) | motif | Discussion-Write | neve | `A [1]` | 13m<br>13m | reed, shuttle, creel |
| T6 | **Close the reed launch-script window tented sessions can rewrite** | [`reed-replay-rewr-followup-f23a98`](design-reed-replay-rewr-followup-f23a98.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>58m | reed, shuttle |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Probe write grants beneath guarded directories** | [`tent-policy-prob-followup-5959d9`](design-tent-policy-prob-followup-5959d9.md) | darn · solid |  | 1 |  | 2h<br>58m | shuttle |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Admit per-worktree state a confined session must not reach in PATTERN-lym-files** | [`pattern-lym-files-confined-state`](design-pattern-lym-files-confined-state.md) | darn · light | T6 |  |  | 24m<br>12m | reed |
| T8 | **Build tenter into the lym binary, used only around agent launch** | [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md) | darn · solid | T7<br>T6 |  |  | 16h<br>57m | shuttle, cli |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Fill every tenter placeholder, give each session its TMPDIR, and refuse a tent that can write lym's per-user state** | [`tenter-placeholders-state-probe`](design-tenter-placeholders-state-probe.md) | darn · solid | T6<br>T7<br>T8 |  |  | 12m<br>12m | shuttle |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Restart a tented session whose Claude token expired, renewing the login outside the tent** | [`tented-token-expiry-restart`](design-tented-token-expiry-restart.md) | darn · solid | T10<br>T8 |  |  | 12m<br>12m | shuttle, claude |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | E1 |  | 4d<br>1h | shed, creel, slack, farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) |  | 3d<br>1h | shuttle, claude |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  | 14h<br>14h | config |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Detect a _tenter/ change at the Bolt pull** | [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md) |  | 14h<br>1h | fabric, shuttle, config |

## [P0 Root: entries under no project](project-root.md) (16)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) | darn · research | landing · Finalize | neve | `A [1]` | 18h<br>12m |  |
| T5 | **A task that asks its writer to wire a sandbox hub is refused at the clone** | [`trial-writer-cannot-wire-hub`](design-trial-writer-cannot-wire-hub.md) | darn · light | Darn-Write | neve | `A [1]` | 2h<br>12m | fabric, loom |
| T12 | **Bug hunt: fabric, the board and pushes** | [`bug-hunt-fabric`](design-bug-hunt-fabric.md) | darn · research | landing · Finalize | neve | `A [1]` | 12m<br>12m | fabric, board |
| T13 | **Bug hunt: the run engine** | [`bug-hunt-runs`](design-bug-hunt-runs.md) | darn · research | landing · Finalize | neve | `A [1]` | 12m<br>12m | batten, loom, shed |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Bug hunt: sessions, mail and the dobby** | [`bug-hunt-sessions`](design-bug-hunt-sessions.md) | darn · research |  | 3 |  | 12m<br>12m | reed, shuttle, creel, dobby |
| T15 | **Bug hunt: the gate and the farm** | [`bug-hunt-gate`](design-bug-hunt-gate.md) | darn · research |  | 4 |  | 12m<br>12m | gate, farm |

### Draft (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | `draft` **A torn circling decision file wedges the review round** | [`circling-decision-torn-wedge`](design-circling-decision-torn-wedge.md) | darn · solid |  |  |  | 4m<br>3m | shed, burler, landing, arbiter |
| T17 | `draft` **A torn arbiter attempt record fails every arbiter read of the run** | [`arbiter-attempt-torn-record`](design-arbiter-attempt-torn-record.md) | darn · solid |  |  |  | 4m<br>3m | loom, arbiter |
| T18 | `draft` **Resuming a killed anchor move discards edits made after the kill** | [`anchor-resume-drops-edits`](design-anchor-resume-drops-edits.md) | darn · solid |  |  |  | 2m<br>1m | fabric |
| T19 | `draft` **A note slug with / or .. reaches files outside the board directory** | [`board-note-slug-path-escape`](design-board-note-slug-path-escape.md) | darn · solid |  |  |  | 3m<br>1m | board |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |

### Bugs (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B8 |  | **A zombie parent-lock holder reads as live and stalls the queue** | [`parentlock-zombie-holder`](design-parentlock-zombie-holder.md) |  | 4m<br>4m | landing, process |
| B9 |  | **Tender resume reads the adopt hold outside the pause record lock** | [`tender-resume-hold-unlocked`](design-tender-resume-hold-unlocked.md) |  | 4m<br>4m | tender |
| B10 |  | **A torn Seed-Child override record leaves stale run settings** | [`seedchild-override-record-torn`](design-seedchild-override-record-torn.md) |  | 4m<br>4m | batten, config |
| B12 |  | **A loop drops a failed-stop write error and leaves the run running** | [`loop-failed-stop-dropped`](design-loop-failed-stop-dropped.md) |  | 4m<br>4m | shed |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>1d | gate |
