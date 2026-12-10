# P7 Bring tenter into lym: the agents lym spawns run confined by tenter

Rendered 2026-12-10 18:12 UTC; every age below is as of then.
Under: [Board](README.md).

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

lym mounts tenter as lym tenter, keeps its config in _tenter/ in Bolt, wraps itself once under tenter, then the network policy and the lyt trial.

Brings tenter into lym, so the agents lym spawns run confined by tenter.

## Design (operator, 2026-12-10)

- tenter (`Knatte18/tenter`) owns the confinement: Landlock, seccomp, namespaces, the network proxy and the config approval.
  lym's own Landlock and seccomp code is gone (662f724f2).
- tenter stays a standalone binary, installed on its own.
  lym starts each agent session it spawns through `tenter` on PATH, with the agent's worktree as its area.
  With no `tenter` on PATH, lym starts the agent as today.
- Only agents run inside tenter; the orch, the dobby and the gates run as today.
- lym inside the area can never widen its own grants; only the operator does, from a host shell.

## Order

1. tenter around each agent spawn.
2. tenter's config directory in Bolt.
3. The network policy, once tenter's network confinement lands.
4. The trial on the sandbox hub `lyt`, before any real hub runs with tenter.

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
| T1 | **Run tenter as its own binary around each agent spawn, when it is installed** | [`tenter-wraps-each-agent`](design-tenter-wraps-each-agent.md) | darn · solid | landing · Finalize | neve | `A [1]` | 5h<br>1h | shuttle, cli |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T1<br>E2<br>E1 |  | 4d<br>43m | shed, creel, slack, farm |

## Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E2 |  | 2d<br>45m | shuttle, claude |
| E2 |  | **Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) | T1 |  | 1d<br>45m | shuttle, config |
| E3 | L | **Build tenter into the lym binary, used only around agent launch** | [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md) | T1 |  | 1h<br>43m | shuttle, cli |
| E4 |  | **Restart running LLM sessions under tenter when tenting turns on, and back when it turns off** | [`tenting-restarts-sessions`](design-tenting-restarts-sessions.md) | T1 |  | 40m<br>40m | shuttle, reed |
