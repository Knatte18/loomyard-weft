# A closed area per hub: lym confined by tenter, its supervisor outside

`closed-area` · Project · feature, creel, cwd, reed, shuttle, claude, codex, dobby, slack, process, git, cli, docs, pattern, termwindow, hibernate, batten, ide, deploy

Decision record: [Sketch](decision-closed-area.md)

Groups the parts of the closed area that remain: the area's network policy and the trial on `lyt`.

## Design

tenter (`Knatte18/tenter`), a library compiled into lym, owns the confinement: Landlock, seccomp, namespaces and the network proxy.
lym's own Landlock and seccomp code is gone (662f724f2), and lym confines its area through tenter v0.1.0 (29eac013c), files only for now.
tenter knows nothing of lym's needs and ships no default grants: lym hands it the full grant list at every start,
files, folders, sockets, environment and network included.
A supervisor outside the area boots it, hands tenter the list and serves the host exits as fixed verbs.
lym inside the area can never widen its own grant list; only the operator adds to it, from a host shell.
The stored decision record (`lym board get closed-area --record`) describes the area as lym built it before tenter;
where it names Landlock ABI 9, a seccomp filter or a socket barrier, tenter now owns that part.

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
