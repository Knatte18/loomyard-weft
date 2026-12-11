# P7 Bring tenter into lym: the agents lym spawns run confined by tenter

Rendered 2026-12-11 15:10 UTC; every age below is as of then.
Under: [Board](README.md).

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

Brings tenter into lym, so the LLM sessions lym spawns, and the code those LLMs write that lym runs, run confined by tenter.
Confining the LLM alone is not enough when an unconfined lym process runs the code it wrote:
gate tiers, raw Verify lines, Drift, the hardener's dev deploy and rename checks a driver runs also run under tenter (operator, 2026-12-10).
lym itself, built from reviewed and landed code, runs unconfined.
The study `docs/research/llm-code-run-unconfined.md` maps every such path.

## Design (operator, 2026-12-10)

- tenter (`Knatte18/tenter`) owns the confinement: Landlock, seccomp, namespaces, the network proxy and the config approval.
  lym's own Landlock and seccomp code is gone (662f724f2).
- tenter stays a standalone binary, installed on its own; building it into lym comes later, at low priority.
- The layered switch `shuttle.tenting`, off by default, decides whether lym confines; a `tenter` on PATH never turns it on.
- While it is on, every LLM session lym starts, the orch's included, runs inside tenter, and so do `lym claude run` and `login`,
  all reading one `_tenter/` in Bolt.
- lym's programs that run no LLM and no agent-written code, such as the dobby and creel's daemon, run outside tenter,
  and lym never wraps itself.
- lym inside a confinement can never widen its own grants; only the operator does, from a host shell.

## Order

1. tenter around each LLM spawn, behind the switch: built in c8d19684a.
2. One `_tenter/` in Bolt for every LLM session: built in 523033968.
3. Restarting running sessions when the switch changes: built in 523033968.
4. Closing the paths where lym runs LLM-written code unconfined, per the study: the tasks of this project.
5. The network policy: the tasks raddle split from its Sketch, tent-account-dir, tent-credentials-out, tent-github-writes and tent-creel-dobby.
6. The trial on the sandbox hub `lyt`, before any real hub runs with tenting on.
7. tenter built into the lym binary, at low priority.

## Aim (operator, 2026-12-05 and 2026-12-08)

- lym works with tenter installed and without it; without it, it works as it does today.
- An agent reaches, for reading as well as writing, only the folders it is allowed, such as its own repository.
- Agents must never be able to send the local source code anywhere in bulk,
  while research work keeps both the code and the web.
  The network's policy is lym's to write and tenter's to enforce: trusted hosts, budgeted public hosts, and the channels lym closes itself.
- Each session gets only the folders its role needs.
- The area is pitched to people outside, so its interface is to be extremely clear:
  the set of folders an agent may work in inside,
  and a strict, short and plainly listed set of what it can reach outside, each host exit and the network named.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Fill tenter's account_dir placeholder at every start and cut tented Claude's nonessential traffic** | [`tent-account-dir`](design-tent-account-dir.md)<br>[Sketch](decision-tent-account-dir.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>1h | shuttle, claude, reed, gate, cwd |
| T6 | **Ship the starting tenter network section and refuse GitHub writes from a tent** | [`tent-github-writes`](design-tent-github-writes.md)<br>[Sketch](decision-tent-github-writes.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>1h | docs, board, landing, loom, git, selfreport, stencil |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Move lym's GitHub, Slack and area tokens out of every tent's reach, and route tented GitHub calls through the policy** | [`tent-credentials-out`](design-tent-credentials-out.md)<br>[Sketch](decision-tent-credentials-out.md) | darn · solid | T4 |  |  | 1h<br>1h | git, cwd, shuttle, slack |
| T14 | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) | darn · solid | T4<br>T6 |  |  | 19h<br>3m | config |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Refuse PR-Review, beam pr verbs and pair teardown GitHub writes inside a tent** | [`tent-github-writ-followup-63b137`](design-tent-github-writ-followup-63b137.md) | darn · light | T6<br>T5 |  |  | 37m<br>4m | landing, git |
| T7 | **Alert on tenter budgets, budget tented Slack posts, and refuse tented-to-untented creel mail** | [`tent-creel-dobby`](design-tent-creel-dobby.md)<br>[Sketch](decision-tent-creel-dobby.md) | darn · light | T5<br>T6 |  |  | 1h<br>59m | creel, dobby, slack, shuttle, docs, pattern |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Write reed's strand identity records and refuse a tent that can reach a tmux socket or lym's guarded state** | [`strand-identity-tent-check`](design-strand-identity-tent-check.md)<br>[Sketch](decision-strand-identity-tent-check.md) | darn · light | T4<br>T5<br>T7<br>T10 |  |  | 1h<br>59m | reed, shuttle, cwd |

## Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Key a tented session TMPDIR per session and clean it up**<br>• the tented TMPDIR is per worktree and never swept; key it per session with cleanup | [`tented-tmpdir-per-session`](design-tented-tmpdir-per-session.md) | darn · light | T4<br>T1 |  |  | 2h<br>4m | shuttle |
| T8 | **Serve the strand broker from creel's daemon with detached host runners, and keep the daemon up while tenting is on** | [`strand-broker-daemon`](design-strand-broker-daemon.md)<br>[Sketch](decision-strand-broker-daemon.md) | arras · solid | T1 |  |  | 1h<br>1h | creel, reed, loom, webster, process, dobby, shuttle |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Route every reed call a tented lym verb makes through creel's strand broker** | [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md)<br>[Sketch](decision-tented-verbs-via-broker.md) | arras · solid | T8 |  |  | 1h<br>1h | shuttle, creel, loom, webster, shed, arbiter, burler, gate, weaver, batten, reed, orch, docs, pattern |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T7 |  | 4d<br>1h | shed, creel, slack, farm |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 54m<br>54m | codex, shuttle |
| E5 |  | **A hub can make each deploy wait for the operator to approve its diff** | [`deploy-needs-operator-approval`](design-deploy-needs-operator-approval.md) |  | 4h<br>4h | landing, batten |
