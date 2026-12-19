# P7 Bring tenter into lym: the agents lym spawns run confined by tenter

Rendered 2026-12-19 09:33 UTC; every age below is as of then.
Under: [Board](README.md).

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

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

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **A tent denies local TCP, so no .NET test runs in it** | [`tent-local-tcp-blocks-vstest`](design-tent-local-tcp-blocks-vstest.md) | darn · light | landing · Finalize | neve | `A [1]` | 12h<br>12h | shuttle |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Tented sessions overrun the 16384 session_bytes budget** | [`tent-session-bytes-overrun`](design-tent-session-bytes-overrun.md) | darn · solid | T4 |  |  | 12h<br>12h | shuttle |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **One tent policy for every language: per-hub agent cache, row tent settings, home toolchains and the tenter release after v0.13.0** | [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md)<br>[Sketch](decision-tent-policy-agent-cache.md) | arras · solid | T4<br>T5<br>T2 |  |  | 13h<br>44m | shuttle, cwd, gate, codex, docs |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Rerun tenter trial step 3 on cs once a tent lets the .NET test host bind**<br>• cs is red at the tented tests; sbone and lyt are green with tenting left on | [`trial-step3-rer-c9a015-decisions`](design-trial-step3-rer-c9a015-decisions.md) | T4 |  | 12h<br>12h | shuttle |
