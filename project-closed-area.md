# P7 Bring tenter into lym: the agents lym spawns run confined by tenter

Rendered 2026-12-10 20:16 UTC; every age below is as of then.
Under: [Board](README.md).

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

Brings tenter into lym, so the LLM sessions lym spawns run confined by tenter.
Only LLMs run under tenter, never code: the gate, deterministic code lym's own work writes, runs unconfined (operator, 2026-12-10).

## Design (operator, 2026-12-10)

- tenter (`Knatte18/tenter`) owns the confinement: Landlock, seccomp, namespaces, the network proxy and the config approval.
  lym's own Landlock and seccomp code is gone (662f724f2).
- tenter stays a standalone binary, installed on its own; building it into lym comes later, at low priority.
- The layered switch `shuttle.tenting`, off by default, decides whether lym confines; a `tenter` on PATH never turns it on.
  A worktree's local layer can turn it on alone, so a single test task can run under tenter.
- While it is on, every LLM session lym starts, the orch's included, runs inside tenter, and so do `lym claude run` and `login`.
  With the switch on and no `tenter` found, each warns and starts unconfined.
- lym's programs that run no LLM and no agent-written code, such as the dobby and creel's daemon, run outside tenter,
  and lym never wraps itself.
- lym inside a confinement can never widen its own grants; only the operator does, from a host shell.

## Order

1. tenter around each LLM spawn, behind the switch: built in c8d19684a, which also wrapped the gate tiers.
2. tenter's one config directory `_tenter/` in Bolt for every LLM session, and the gate tiers out of tenter again.
3. Restarting running sessions when the switch changes.
4. The network policy.
5. The trial on the sandbox hub `lyt`, before any real hub runs with tenting on.
6. tenter built into the lym binary, at low priority.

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
| T3 | **Run gate tiers, raw Verify lines, Drift, the hardener deploy and rename checks under the hub _tenter** | [`tent-gate-family`](design-tent-gate-family.md) | darn · solid | starting · Worktree-Create | neve |  | 49m<br>49m | gate, drift, webster, profiles |
| T4 | **lym git calls ignore repository hooks and program-running git config** | [`gitexec-hardening`](design-gitexec-hardening.md) | darn · solid | landing · Finalize | neve | `A [1]` | 49m<br>49m | git, fabric |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Worktree config layer refuses executable keys and shuttle.tenting** | [`worktree-config-no-exec`](design-worktree-config-no-exec.md) | darn · solid |  | 1 |  | 49m<br>49m | config, reed, shuttle |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Refuse a session launch whose tent can write lym-run files** | [`tent-policy-probe`](design-tent-policy-probe.md) | darn · solid | T5 |  |  | 49m<br>0m | shuttle, claude |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | E1 |  | 4d<br>1h | shed, creel, slack, farm |

## Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Reed rebuilds the tenter wrap at every strand revival instead of replaying reed.json** | [`reed-replay-rewrap`](design-reed-replay-rewrap.md) |  | 0m<br>0m | reed, shuttle |
| B2 |  | **A lym verb inside a tent never starts a hub daemon that dies with the tent** | [`daemon-in-tent`](design-daemon-in-tent.md) |  | 0m<br>0m | shuttle, creel, farm |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) |  | 2d<br>1h | shuttle, claude |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  | 22m<br>22m | config |
| E3 | L | **Build tenter into the lym binary, used only around agent launch** | [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md) |  | 3h<br>2h | shuttle, cli |
| E4 |  | **Detect a _tenter/ change at the Bolt pull** | [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md) |  | 16m<br>16m | shuttle, config |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **One shared _tenter in Bolt for every LLM session, and restart sessions when tenting changes**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) |  | 1d<br>1h | shuttle, config, reed |
