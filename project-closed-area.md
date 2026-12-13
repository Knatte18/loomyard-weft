# P7 Bring tenter into lym: the agents lym spawns run confined by tenter

Rendered 2026-12-13 12:24 UTC; every age below is as of then.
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
- lym is built with tenter as a Go module and runs it as its own `lym tenter` verb (63ab82d29).
- The layered switch `shuttle.tenting`, off by default, decides whether lym confines.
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
7. tenter built into the lym binary: built in 63ab82d29.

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

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Check the farm socket peer's worktree and render its tier commands in the listener**<br>• the listener trusts a lease request's worktree label and relays the caller's own command lines | [`farm-socket-peer-checks`](design-farm-socket-peer-checks.md) | darn · light | starting · Worktree-Create | neve |  | 1d<br>1d | farm, gate |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Run lym's host git in a worktree only while tenter has frozen the tented start** | [`git-under-tent-freeze`](design-git-under-tent-freeze.md) | darn · solid |  | 2 |  | 1d<br>48m | git, shuttle |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Inline reed builders a tented verb may still reach** | [`tented-reed-builders-unrouted`](design-tented-reed-builders-unrouted.md) | darn · solid | T1 |  |  | 1d<br>46m | reed, shuttle, loom, orch, batten, tender, slack, cwd |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Remove the closed area and the lym area verb from the code** | [`remove-closed-area`](design-remove-closed-area.md) | darn · solid | T10 |  |  | 15m<br>15m | config, slack, shuttle, claude, docs, pattern |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-11: runs once everything for tenter and the area in lym is in place<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 6d<br>1d | shed, creel, slack, farm |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  |  | 1d<br>1d | codex, shuttle |
| E2 |  | **Agents never write files that editors or direnv run on open** | [`agents-never-write-autorun-files`](design-agents-never-write-autorun-files.md) |  |  | 29m<br>29m | shuttle, batten, ide |
| E4 |  | **Route tented git writes through a git shim and the broker** | [`tent-git-writes-via-broker`](design-tent-git-writes-via-broker.md) | R2 |  | 1m<br>1m | shuttle, creel, fabric, git |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T9 | **Route every reed call a tented lym verb makes through creel's strand broker** | [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md)<br>[Sketch](decision-tented-verbs-via-broker.md) |  | 1d<br>1d | shuttle, creel, loom, webster, shed, arbiter, burler, gate, weaver, batten, reed, orch, docs, pattern |
