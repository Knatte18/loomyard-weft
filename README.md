# Board

Rendered 2026-12-11 18:47 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 19d 1h left, until Dec 30 19:48 UTC; `B [2]` 16d 14h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (8)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Key a tented session TMPDIR per session and clean it up**<br>• the tented TMPDIR is per worktree and never swept; key it per session with cleanup | [`tented-tmpdir-per-session`](design-tented-tmpdir-per-session.md) | darn · light | Darn-Write | neve | `A [1]` | 6h<br>3h | shuttle |
| T8 | **Serve the strand broker from creel's daemon with detached host runners, and keep the daemon up while tenting is on** | [`strand-broker-daemon`](design-strand-broker-daemon.md)<br>[Sketch](decision-strand-broker-daemon.md) | arras · solid | Plan-Write | neve | `A [1]` | 4h<br>4h | creel, reed, loom, webster, process, dobby, shuttle |
| T14 | **Check that the tenter config lym writes matches tenter's lym-agent test data** | [`tenter-policy-drift-check`](design-tenter-policy-drift-check.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 1h<br>39m | shuttle |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Test what the gate farm listener accepts from a tented session** | [`farm-listener-tent-test`](design-farm-listener-tent-test.md) | darn · light |  | 2 |  | 1h<br>39m | farm, gate |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Route every reed call a tented lym verb makes through creel's strand broker** | [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md)<br>[Sketch](decision-tented-verbs-via-broker.md) | arras · solid | T8 |  |  | 4h<br>4h | shuttle, creel, loom, webster, shed, arbiter, burler, gate, weaver, batten, reed, orch, docs, pattern |
| T19 | **Refuse a creel post whose claimed sender does not match its peer** | [`creel-sender-spoof-check`](design-creel-sender-spoof-check.md) | darn · solid | T8 |  |  | 1h<br>39m | creel |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-11: runs once everything for tenter and the area in lym is in place<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T3<br>T8<br>T9<br>T14<br>T19<br>T20 |  | 5d<br>4m | shed, creel, slack, farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 4h<br>4h | codex, shuttle |

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Squash old weft history periodically**<br>• Weft holds 45k commits; squash each day older than a week into one commit automatically. | [`weft-history-squash`](design-weft-history-squash.md) | motif · solid | Discussion-Burler-Review | neve | `B [2]` | 45m<br>44m | fabric, git |
| T11 | **Drop the stub Friction-Reflect row once no run can stand at it**<br>• the stub row stays only so a status naming it resumes; drop it once no hub holds such a run | [`drop-friction-reflect-row`](design-drop-friction-reflect-row.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 1h<br>39m | loom, shed, friction |
| T13 | **kwinplace never sees its script markers when the user has no per-user journal** | [`kwinplace-no-user-journal`](design-kwinplace-no-user-journal.md) | darn · light | Code-Bouncer | neve | `B [2]` | 24m<br>22m | reed |
| T15 | **Run the whole-repository guards after the writer, fixed by a gate fixer**<br>• 79 of 334 darn runs failed Finalize only on cmd/lym and internal/pattern guards the darn-write key never runs; about 1.8 min a run | [`writer-gate-runs-guards`](design-writer-gate-runs-guards.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 1h<br>27m | gate, darn, landing |
| T18 | **Fix the tier 2 tests that fail Finalize again and again**<br>• 106 darn runs had a Finalize tier 2 failure outside the guards, led by TestArea and TestRunnerMode; 0.5 to 1 min a run, rough | [`finalize-recurring-flakes`](design-finalize-recurring-flakes.md) | darn · solid | Darn-Write | neve | `A [1]` | 1h<br>39m | gate, landing, testkit |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Move the halts and full cells, add cell overrides every Decide caller resolves, and show the resolved table** | [`autonomy-cells-overrides`](design-autonomy-cells-overrides.md)<br>[Sketch](decision-autonomy-cells-overrides.md) | arras · solid |  | 1 |  | 1h<br>1h | orch, config, dobby, loom, shed, arbiter, board, landing, drift, cwd, slack, heddle, stencil, pattern, docs |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Run Finalize over the whole tree again**<br>• Revert 5199821a0: Finalize gates the whole tree at every landing. | [`finalize-whole-tree-again`](design-finalize-whole-tree-again.md) | darn · light | T15<br>T18 |  |  | 4m<br>4m | landing, gate |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>4d | codex, claude |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Finalize gate reruns every time the parent branch moves, docs-only moves included** | [`finalize-gate-reruns-on-move`](design-finalize-gate-reruns-on-move.md) |  | 24m<br>24m | landing, gate |

### Done (2)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T4 | **Send Slack only knock-offs, their reminders and replies to the operator's messages, and tie a thread answer to its knock-off** | [`autonomy-slack-knockoffs`](design-autonomy-slack-knockoffs.md)<br>[Sketch](decision-autonomy-slack-knockoffs.md) |  | 1h<br>1h | slack, creel, dobby, report, orch, stencil, docs |
| T12 | **Release raddle-filed drafts when a park lift meets their filing in the board replay** | [`raddle-files-rel-followup-51b9b4`](design-raddle-files-rel-followup-51b9b4.md) |  | 1h<br>39m | board |
