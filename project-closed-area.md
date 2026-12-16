# P7 Bring tenter into lym: the agents lym spawns run confined by tenter

Rendered 2026-12-16 19:27 UTC; every age below is as of then.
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
- While it is on, every LLM session lym starts in a task worktree runs inside tenter, and so do `lym claude run` and `login`,
  all reading one `_tenter/` in Bolt.
  The orch and every other session in the prime run unconfined, since a tented start there is refused (operator, 2026-12-14).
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

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Third tenter trial on the sandbox hubs lyt, cs and sbone**<br>• Recheck daily use and cost on lyt, and run steps 1 to 5 on cs and sbone, before loomyard turns tenting on | [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md) | darn · driver | Darn-Write | neve | `B [2]` | 1h<br>1h | shuttle |
| T11 | **Let a tented agent drive its sandbox hubs through lym verbs**<br>• A tented agent runs lym verbs on the hubs its creel.sandbox_hubs lists through the broker, with no file grant there | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md)<br>[Sketch](decision-loomyard-tenter-grants-lyt.md) | raddle | Raddle-File | neve | `B [2]` | 3d<br>6m | shuttle |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **lym sandbox: the closed verb table, its admission and the host runner** | [`sandbox-verb-host`](design-sandbox-verb-host.md)<br>[Sketch](decision-sandbox-verb-host.md) | darn · light |  | 1 |  | 0m<br>0m | creel, shuttle, config, loom |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Make a commit through the git shim fast**<br>• Cut the brokered commit from about 200 ms while keeping it synchronous | [`gitshim-faster-commit`](design-gitshim-faster-commit.md) | darn · solid | T3 |  |  | 1h<br>45m | git |
| T10 | **lym sandbox from a tent: the sandbox broker request, placement and docs** | [`sandbox-verb-broker`](design-sandbox-verb-broker.md)<br>[Sketch](decision-sandbox-verb-broker.md) | darn · light | T4 |  |  | 0m<br>0m | creel, drift, shuttle, pattern, docs |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Run agents on the git shim without the rest of tenting**<br>• A shim state of shuttle.tenting that puts the git shim on PATH with no tenter confinement | [`tenting-shim-only`](design-tenting-shim-only.md) | darn · solid | T3<br>T8 |  |  | 1h<br>54m | shuttle, git |
