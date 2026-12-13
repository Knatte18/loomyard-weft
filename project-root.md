# P0 Root: entries under no project

Rendered 2026-12-13 17:15 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 1d<br>1d | reed |

## Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Send a triage line after a quiet period and after the filing run ends**<br>• Batch triage by quiet period and run end, not by a fixed wait from each note | [`triage-quiet-period`](design-triage-quiet-period.md) | darn · light |  |  |  | 51m<br>1m | orch |
| T2 | `draft` **Name the creel exception in the hub-write refusal and the overview**<br>• Two text gaps 7506da0d2 left | [`sandbox-creel-exception-text`](design-sandbox-creel-exception-text.md) | darn · light |  |  |  | 17m<br>1m | config, docs |
| T5 | `draft` **Sketch the hub view as static SVGs with the operator** | [`gui-sketches`](design-gui-sketches.md) | sampler |  |  |  | 2h<br>2h | board, docs |
| T8 | `draft` **Tented broker test writes an approval entry into the user's real tenter store** | [`broker-test-tenter-store`](design-broker-test-tenter-store.md) | darn · light |  |  |  | 1m<br>0m | creel, shuttle |
| T9 | `draft` **claude.keep_warm_cap 60s floor leaves no test seam and passes plan review as a shorter value** | [`keep-warm-cap-test-seam`](design-keep-warm-cap-test-seam.md) | darn · light |  |  |  | 1m<br>0m | claude, creel, config, stencil |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Run lym reed retile on osl46 and check the panes tile**<br>• Trial 2 of the kwinplace session-bus proof, left out of its run. | [`kwinplace-retile-trial`](design-kwinplace-retile-trial.md) |  | 1m<br>0m | reed |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>6d | codex, claude |

## Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Burler fixer per-finding commit sweeps in files an earlier finding left staged by git rm** | [`fixer-commit-staged-sweep`](design-fixer-commit-staged-sweep.md) |  | 1m<br>1m | burler |
| B2 |  | **Burler fixer gates only changed packages and misses repository-wide guards** | [`fixer-gate-repo-guards`](design-fixer-gate-repo-guards.md) |  | 1m<br>1m | burler, gate, stencil |
| B3 |  | **Burler fork audit halts a run on git writes in a throwaway repo the fork created under .scratch** | [`burler-audit-shell-var-dir`](design-burler-audit-shell-var-dir.md) |  | 1m<br>1m | burler, stencil |

## Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 2h<br>58m | shuttle |
