# Board

Rendered 2026-12-15 17:53 UTC; every age below is as of then.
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
| Re-login | `A [1]` 15d 1h left, until Dec 30 19:48 UTC; `B [2]` 12d 15h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (5)

[`peer-machines`](design-peer-machines.md) · Age 2h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Peers approved on both sides: the peer record, offer tokens, hub peer lists and the server's per-peer policy** | [`peer-link-core`](design-peer-link-core.md)<br>[Sketch](decision-peer-link-core.md) | arras · solid | halted · Weave · Weaver | neve | `A [1]` | 2h<br>2h | farm, gate, cwd, process |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Own-user farm server: subordinate ids, a home mask and per-peer directories** | [`peer-own-user-runner`](design-peer-own-user-runner.md)<br>[Sketch](decision-peer-own-user-runner.md) | darn · light | T6 |  |  | 2h<br>2h | farm, cwd |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Peer logins over SSH: lym farm entry, the peer setup script, the lym peer link relay and one listener connection per peer** | [`peer-ssh-entry-link`](design-peer-ssh-entry-link.md)<br>[Sketch](decision-peer-ssh-entry-link.md) | arras · solid | T7 |  |  | 2h<br>2h | farm, gate, testkit, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Placement across connected peers, and keep-off by language row** | [`peer-placement-keep-off`](design-peer-placement-keep-off.md)<br>[Sketch](decision-peer-placement-keep-off.md) | darn · light | T8 |  |  | 2h<br>2h | farm, gate, process |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **The serving machine's peer runs in lym farm watch and the hub view, releases over every peer link, and the docs** | [`peer-watch-release-docs`](design-peer-watch-release-docs.md)<br>[Sketch](decision-peer-watch-release-docs.md) | darn · light | T9 |  |  | 2h<br>2h | farm, cwd, docs, heddle |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (0)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

## [P0 Root: entries under no project](project-root.md) (12)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **lint-pattern headroom check fails a parent merge that gate test passes** | [`lint-pattern-headroom-merge-base`](design-lint-pattern-headroom-merge-base.md) | darn · light | Darn-Write | neve | `A [1]` | 6m<br>4m | pattern, gate, landing, loom |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **loom insert-card and remove-card edits are refused by validate-plan** | [`insert-card-validate-plan-clash`](design-insert-card-validate-plan-clash.md) | darn · light | T12 |  |  | 5m<br>3m | loom, parsers |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Fake farm end reads have no deadline; a hung row costs the 20 minute test timeout** | [`fake-farm-end-read-deadline`](design-fake-farm-end-read-deadline.md) | darn · light | T8 |  |  | 6m<br>3m | farm, testkit, gate |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Tented agent gate call and rm guard refused under the tent policy** | [`tent-gate-refused-account-grant`](design-tent-gate-refused-account-grant.md) | darn · solid | T6<br>T8<br>T9 |  |  | 30m<br>25m | gate, shuttle |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **An EXTERNAL creel inject reaches an orch with no sender stamp and reads as the operator's typing** | [`creel-inject-external-no-stamp`](design-creel-inject-external-no-stamp.md) | darn · light | T10 |  |  | 3h<br>2h | creel, orch |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A live darn session is read as dead (process-gone), so creel delivers it no mail** | [`darn-live-session-read-dead`](design-darn-live-session-read-dead.md) | darn · light | T10<br>T2 |  |  | 3h<br>2h | tender, creel, darn, loom, reed |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **lym reed attach --help boots the session instead of printing help** | [`reed-attach-help-boots`](design-reed-attach-help-boots.md) | darn · light | T5 |  |  | 26m<br>25m | reed |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Card gate can name a package its own card deletes; weaver stops after long attempts** | [`card-gate-names-deleted-package`](design-card-gate-names-deleted-package.md) | darn · light |  |  |  | 5m<br>4m | loom, webster, gate |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Second lyt trial: steps 4 to 7 of the tenter area trial** | [`area-trial-lyt-steps-4-7`](design-area-trial-lyt-steps-4-7.md) | T3 |  | 30m<br>30m | shuttle, gate |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 9d<br>9h | codex, shuttle |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | T3 |  | 2d<br>26m | shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Review any remote branch, PR or not, in its own pair and session** | [`review-branch-own-session`](design-review-branch-own-session.md) |  | 1h<br>1h | fabric, reed, shuttle |
