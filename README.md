# Board

Rendered 2026-12-11 18:02 UTC; every age below is as of then.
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
| Re-login | `A [1]` 19d 1h left, until Dec 30 19:48 UTC; `B [2]` 16d 15h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (9)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Write reed's strand identity records and refuse a tent that can reach a tmux socket or lym's guarded state** | [`strand-identity-tent-check`](design-strand-identity-tent-check.md)<br>[Sketch](decision-strand-identity-tent-check.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 3h<br>3h | reed, shuttle, cwd |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Key a tented session TMPDIR per session and clean it up**<br>• the tented TMPDIR is per worktree and never swept; key it per session with cleanup | [`tented-tmpdir-per-session`](design-tented-tmpdir-per-session.md) | darn · light | T1 |  |  | 5h<br>2h | shuttle |
| T8 | **Serve the strand broker from creel's daemon with detached host runners, and keep the daemon up while tenting is on** | [`strand-broker-daemon`](design-strand-broker-daemon.md)<br>[Sketch](decision-strand-broker-daemon.md) | arras · solid | T1 |  |  | 3h<br>3h | creel, reed, loom, webster, process, dobby, shuttle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Route every reed call a tented lym verb makes through creel's strand broker** | [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md)<br>[Sketch](decision-tented-verbs-via-broker.md) | arras · solid | T8 |  |  | 3h<br>3h | shuttle, creel, loom, webster, shed, arbiter, burler, gate, weaver, batten, reed, orch, docs, pattern |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 5d<br>30m | shed, creel, slack, farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 3h<br>3h | codex, shuttle |
| E4 |  | **Check that the tenter config lym writes matches tenter's lym-agent test data** | [`tenter-policy-drift-check`](design-tenter-policy-drift-check.md) |  | 41m<br>41m | shuttle |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Refuse a creel post whose claimed sender does not match its peer** | [`creel-sender-spoof-check`](design-creel-sender-spoof-check.md) | T8 |  | 47m<br>47m | creel |
| F2 |  | **Test what the gate farm listener accepts from a tented session** | [`farm-listener-tent-test`](design-farm-listener-tent-test.md) |  |  | 47m<br>47m | farm, gate |

## [P0 Root: entries under no project](project-root.md) (14)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Prune the autonomy module's forward files and answerer directories**<br>• Forwards and answerers under .lym/autonomy pile up forever; remove them automatically once settled or past a bound. | [`autonomy-forwards-prune`](design-autonomy-forwards-prune.md) | darn · light | starting · Worktree-Create | neve |  | 1m<br>0m | dobby, cleanup |
| T4 | **Send Slack only knock-offs, their reminders and replies to the operator's messages, and tie a thread answer to its knock-off** | [`autonomy-slack-knockoffs`](design-autonomy-slack-knockoffs.md)<br>[Sketch](decision-autonomy-slack-knockoffs.md) | darn · solid | Darn-Write | neve | `B [2]` | 23m<br>23m | slack, creel, dobby, report, orch, stencil, docs |
| T5 | **Narrow Finalize's tier 1 and tier 2 to the task diff and its dependents**<br>• 511 of 565 Finalize calls ran tier 2 over the whole tree, 2 calls a run; narrowing saves 0.4 to 3.3 min a run by host | [`finalize-narrow-tiers`](design-finalize-narrow-tiers.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 36m<br>25m | landing, gate, loom, shed |
| T13 | **Reflect friction notes of several runs in one dobby agent** | [`dobby-friction-reflection`](design-dobby-friction-reflection.md)<br>[Sketch](decision-dobby-friction-reflection.md) | darn · light | Describe | neve | `A [1]` | 2h<br>2h | dobby, friction, loom, cwd, stencil, pattern, docs |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Squash old weft history periodically**<br>• Weft holds 45k commits; squash each day older than a week into one commit automatically. | [`weft-history-squash`](design-weft-history-squash.md) | motif · solid |  | 1 |  | 1m<br>0m | fabric, git |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Move the halts and full cells, add cell overrides every Decide caller resolves, and show the resolved table** | [`autonomy-cells-overrides`](design-autonomy-cells-overrides.md)<br>[Sketch](decision-autonomy-cells-overrides.md) | arras · solid | T4 |  |  | 23m<br>23m | orch, config, dobby, loom, shed, arbiter, board, landing, drift, cwd, slack, heddle, stencil, pattern, docs |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>4d | codex, claude |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Fix the doc comment on pullRequestRecordCommitter: inside a tent it commits and skips only the push** | [`pr-record-committer-doc`](design-pr-record-committer-doc.md) |  | 27m<br>27m | landing |

### Enhancements (6)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Drop the stub Friction-Reflect row once no run can stand at it**<br>• the stub row stays only so a status naming it resumes; drop it once no hub holds such a run | [`drop-friction-reflect-row`](design-drop-friction-reflect-row.md) |  | 57m<br>57m | loom, shed, friction |
| E3 |  | **Release raddle-filed drafts when a park lift meets their filing in the board replay** | [`raddle-files-rel-followup-51b9b4`](design-raddle-files-rel-followup-51b9b4.md) |  | 52m<br>52m | board |
| E5 |  | **Run the whole-repository guards in the writer's gate keys**<br>• 79 of 334 darn runs failed Finalize only on cmd/lym and internal/pattern guards the darn-write key never runs; about 1.8 min a run | [`writer-gate-runs-guards`](design-writer-gate-runs-guards.md) |  | 36m<br>36m | gate, darn, landing |
| E6 |  | **Write the change description while Finalize merges and gates** | [`describe-beside-finalize`](design-describe-beside-finalize.md) |  | 20m<br>20m | landing, loom, shed |
| E7 |  | **Check a continued BLOCKING fix with the Bouncer's verify, not a full second round**<br>• 106 of 334 darn runs ran a second Code-Review round after an arbiter continue; up to 1.5 min a run, after a read of the 31 round-2 BLOCKING findings | [`code-round2-verify-fix`](design-code-round2-verify-fix.md) |  | 36m<br>36m | burler, loom, arbiter |
| E9 |  | **Fix the tier 2 tests that fail Finalize again and again**<br>• 106 darn runs had a Finalize tier 2 failure outside the guards, led by TestArea and TestRunnerMode; 0.5 to 1 min a run, rough | [`finalize-recurring-flakes`](design-finalize-recurring-flakes.md) |  | 36m<br>36m | gate, landing, testkit |
