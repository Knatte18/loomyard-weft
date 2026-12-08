# P7 A closed area per hub: lym confined by tenter, its supervisor outside

Rendered 2026-12-08 12:29 UTC; every age below is as of then.
Under: [Board](README.md).

[`closed-area`](design-closed-area.md) · Age 12d · Owner `neve`

Groups the parts of the closed area that remain: lym calling tenter, the area's network policy and the trial on `lyt`.

## Design

tenter (`Knatte18/tenter`), a library compiled into lym, owns the confinement: Landlock, seccomp, namespaces and the network proxy.
lym's own Landlock and seccomp code is gone (662f724f2), and every area start refuses until lym calls tenter.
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

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **lym calls tenter for the area confinement**<br>• Add tenter at its tagged version, hand it lym full grant list at every start, and keep the list where the area cannot write it. | [`lym-calls-tenter`](design-lym-calls-tenter.md) | darn · solid | landing · Finalize | neve | `A [1]` | 2h<br>58m | reed, config |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T2 |  | 1d<br>2h | shed, creel, slack, farm |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym side of tenter network confinement: policy, alerts and the channels tenter cannot see**<br>• lym writes the network and env policy for each tenter start, watches tenter alerts, and closes exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | T2 |  | 3h<br>1h | shuttle, claude |
| E3 |  | **Narrow the area's creel directory rule to sockets** | [`lym-calls-tenter-followup-083fbf`](design-lym-calls-tenter-followup-083fbf.md) |  |  | 10m<br>10m | config |
