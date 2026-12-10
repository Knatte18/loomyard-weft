# P7 Bring tenter into lym: lym confined by tenter, its supervisor outside

Rendered 2026-12-10 12:50 UTC; every age below is as of then.
Under: [Board](README.md).

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

lym mounts tenter as lym tenter, keeps its config in _tenter/ in Bolt, wraps itself once under tenter, then the network policy and the lyt trial.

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

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 3d<br>2d | shed, creel, slack, farm |

## Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E2 |  | 2d<br>5h | shuttle, claude |
| E2 |  | **Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) |  |  | 1d<br>5h | shuttle, config |
| E7 |  | **Keep lym's root flags out of the lym tenter subtree** | [`lym-tenter-verb-followup-53e266`](design-lym-tenter-verb-followup-53e266.md) |  |  | 11m<br>11m | cli |
| E8 |  | **Open LYM_LOG_FILE lazily in the logger** | [`lym-tenter-verb-followup-50513b`](design-lym-tenter-verb-followup-50513b.md) |  |  | 11m<br>11m | logger |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Mount tenter CLI verbatim as lym tenter**<br>• Bump tenter to its Cobra CLI release and mount its root command as lym tenter, adding no behaviour; waits on that tenter release. | [`lym-tenter-verb`](design-lym-tenter-verb.md) |  | 5h<br>33m | cli, shuttle |
