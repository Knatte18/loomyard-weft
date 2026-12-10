# Bring tenter into lym: lym confined by tenter, its supervisor outside

`closed-area` · Project · feature, creel, cwd, reed, shuttle, claude, codex, dobby, slack, process, git, cli, docs, pattern, termwindow, hibernate, batten, ide, deploy

Decision record: [Sketch](decision-closed-area.md)

Brings tenter into lym, so lym runs confined by tenter with its supervisor outside.

## Design (operator, 2026-12-09 and 2026-12-10)

- tenter (`Knatte18/tenter`) owns the confinement: Landlock, seccomp, namespaces, the network proxy and the config approval.
  lym's own Landlock and seccomp code is gone (662f724f2).
- Today lym confines its area by calling tenter's library function `Restrict` (tenter v0.1.0, 29eac013c), files only,
  from grants in a machine-local file; tenter's mount, network namespace and approval never apply on that path.
- lym mounts tenter's CLI verbatim as `lym tenter`, running tenter's own code and adding no behaviour,
  so tenter's own tests of `tenter run` cover lym's path.
- Config lives in one `_tenter/` directory in the hub's Bolt checkout, which only the operator edits and approves;
  when tenter is on, `lym` wraps itself once at the outermost start through `lym tenter run`,
  with a supervisor that starts outside.
  The note `tenter-config-dir-in-bolt` holds that design in full.
- lym inside the area can never widen its own grants; only the operator does, from a host shell.

## Order

1. `lym tenter`: mount tenter's CLI once tenter exports it as a Cobra command.
2. `_tenter/` in Bolt and the wrap once, once tenter's config directory lands.
3. The network policy, once tenter's network confinement lands.
4. The trial on the sandbox hub `lyt`, before any real hub turns the area on.

## Aim (operator, 2026-12-05 and 2026-12-08)

- lym works on a hub with an area and on a hub without one; a hub without one works as it does today.
- One per-hub switch, `area.enabled`, chooses between the two: off by default now, on by default once the area is ready.
- In time all of lym runs inside the area.
  An agent reaches, for reading as well as writing, only the folders it is allowed, such as its own repository.
- Agents must never be able to send the local source code anywhere in bulk,
  while research work keeps both the code and the web.
  The network's policy is lym's to write and tenter's to enforce: trusted hosts, budgeted public hosts, and the channels lym closes itself.
- Each session gets only the folders its role needs.
- The area is pitched to people outside, so its interface is to be extremely clear:
  the set of folders a lym process may work in inside,
  and a strict, short and plainly listed set of what it can reach outside, each host exit and the network named.
