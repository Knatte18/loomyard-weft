# Board

Rendered 2026-12-13 17:52 UTC; every age below is as of then.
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
| Re-login | `A [1]` 17d 1h left, until Dec 30 19:48 UTC; `B [2]` 14d 15h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (7)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Run tented merge steps and Master's reset on the host on the own branch** | [`tent-git-host-runs`](design-tent-git-host-runs.md)<br>[Sketch](decision-tent-git-host-runs.md) | arras · solid | Plan-Burler-Fix | neve | `A [1]` | 58m<br>58m | fabric, git, creel, loom, webster, shuttle, cwd, pattern, stencil |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Send a tented session's git writes through a git shim and a typed broker request** | [`tent-git-shim-broker`](design-tent-git-shim-broker.md)<br>[Sketch](decision-tent-git-shim-broker.md) | arras · solid | T4 |  |  | 58m<br>58m | shuttle, claude, creel, git, fabric, cwd, cli, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Drop the tent's code-store write grants and refuse a tent that can still write it** | [`tent-git-grants-drop`](design-tent-git-grants-drop.md)<br>[Sketch](decision-tent-git-grants-drop.md) | darn · light | T4<br>T6<br>T10 |  |  | 58m<br>55m | shuttle, pattern |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | `draft` **Mirror the tenter v0.4.0 lym-agent policy into the agent policy** | [`autorun-files-read-only-policy`](design-autorun-files-read-only-policy.md) | darn |  |  |  | 4h<br>2h |  |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of agents under tenter on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 7d<br>2h | shed, creel, slack, farm |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  |  | 2d<br>2d | codex, shuttle |
| E2 |  | **Run quarry delta git through gitexec and the tent freeze** | [`git-under-tent-f-followup-1aebb4`](design-git-under-tent-f-followup-1aebb4.md) | `qry:git-runner (gone)` |  | 4h<br>0m | git, quarry |

## [P0 Root: entries under no project](project-root.md) (11)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send a triage line after a quiet period and after the filing run ends**<br>• Batch triage by quiet period and run end, not by a fixed wait from each note | [`triage-quiet-period`](design-triage-quiet-period.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 1h<br>39m | orch |
| T2 | **Name the creel exception in the hub-write refusal and the overview**<br>• Two text gaps 7506da0d2 left | [`sandbox-creel-exception-text`](design-sandbox-creel-exception-text.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 55m<br>28m | config, docs |
| T8 | **Tented broker test writes an approval entry into the user's real tenter store** | [`broker-test-tenter-store`](design-broker-test-tenter-store.md) | darn · light | landing · Finalize | neve | `A [1]` | 39m<br>37m | creel, shuttle |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Fork audit misses a push-redirect key held in a shell variable**<br>• An unexpanded git config key passes the push-redirect check. | [`burler-push-redirect-var-key`](design-burler-push-redirect-var-key.md) | darn · light |  | 1 |  | 0m<br>0m | burler |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Release triaged tasks in the triage step where the orch holds the release**<br>• Skip the draft offer round trip for triage drafts at full autonomy. | [`triage-release-at-full`](design-triage-release-at-full.md) | darn · light | T1 |  |  | 28m<br>27m | dobby, orch |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Dobby retries a start that failed on a held board lock instead of mailing the orch**<br>• A transient board-lock failure at task start needs no orch step. | [`dobby-start-board-lock-retry`](design-dobby-start-board-lock-retry.md) | darn · light | T3 |  |  | 27m<br>27m | dobby, board |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Let the triage agent title a bundle it merges**<br>• The triage agent escalates a bundle because it may not set its title. | [`triage-agent-bundle-title`](design-triage-agent-bundle-title.md) | darn · light | T12 |  |  | 20m<br>20m | dobby |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Sketch the hub view as static SVGs with the operator** | [`gui-sketches`](design-gui-sketches.md) | sampler |  |  |  | 2h<br>2h | board, docs |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Run lym reed retile on osl46 and check the panes tile**<br>• Trial 2 of the kwinplace session-bus proof, left out of its run. | [`kwinplace-retile-trial`](design-kwinplace-retile-trial.md) |  | 39m<br>38m | reed |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>6d | codex, claude |

### Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 2h<br>1h | shuttle |
