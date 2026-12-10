# Bring tenter into lym: the agents lym spawns run confined by tenter

`closed-area` · Project · feature, creel, cwd, reed, shuttle, claude, codex, dobby, slack, process, git, cli, docs, pattern, termwindow, hibernate, batten, ide, deploy

Decision record: [Sketch](decision-closed-area.md)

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
