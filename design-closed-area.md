# Bring tenter into lym: the agents lym spawns run confined by tenter

`closed-area` · Project · feature, creel, cwd, reed, shuttle, claude, codex, dobby, slack, process, git, cli, docs, pattern, termwindow, hibernate, batten, ide, deploy

Decision record: [Sketch](decision-closed-area.md)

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
