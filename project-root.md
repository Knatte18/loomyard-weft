# P0 Root: entries under no project

Rendered 2026-12-13 17:44 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send a triage line after a quiet period and after the filing run ends**<br>• Batch triage by quiet period and run end, not by a fixed wait from each note | [`triage-quiet-period`](design-triage-quiet-period.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 1h<br>31m | orch |
| T8 | **Tented broker test writes an approval entry into the user's real tenter store** | [`broker-test-tenter-store`](design-broker-test-tenter-store.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 31m<br>29m | creel, shuttle |
| T11 | **Burler fork audit halts a run on git writes in a throwaway repo the fork created under .scratch** | [`burler-audit-shell-var-dir`](design-burler-audit-shell-var-dir.md) | darn · light | Describe | neve | `A [1]` | 31m<br>24m | burler, stencil |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Name the creel exception in the hub-write refusal and the overview**<br>• Two text gaps 7506da0d2 left | [`sandbox-creel-exception-text`](design-sandbox-creel-exception-text.md) | darn · light |  | 1 |  | 47m<br>21m | config, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Release triaged tasks in the triage step where the orch holds the release**<br>• Skip the draft offer round trip for triage drafts at full autonomy. | [`triage-release-at-full`](design-triage-release-at-full.md) | darn · light | T1 |  |  | 20m<br>19m | dobby, orch |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Dobby retries a start that failed on a held board lock instead of mailing the orch**<br>• A transient board-lock failure at task start needs no orch step. | [`dobby-start-board-lock-retry`](design-dobby-start-board-lock-retry.md) | darn · light | T3 |  |  | 19m<br>19m | dobby, board |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Let the triage agent title a bundle it merges**<br>• The triage agent escalates a bundle because it may not set its title. | [`triage-agent-bundle-title`](design-triage-agent-bundle-title.md) | darn · light | T12 |  |  | 13m<br>13m | dobby |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Sketch the hub view as static SVGs with the operator** | [`gui-sketches`](design-gui-sketches.md) | sampler |  |  |  | 2h<br>2h | board, docs |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Run lym reed retile on osl46 and check the panes tile**<br>• Trial 2 of the kwinplace session-bus proof, left out of its run. | [`kwinplace-retile-trial`](design-kwinplace-retile-trial.md) |  | 31m<br>30m | reed |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>6d | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 2h<br>1h | shuttle |

## Done (2)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T9 | **claude.keep_warm_cap 60s floor leaves no test seam and passes plan review as a shorter value** | [`keep-warm-cap-test-seam`](design-keep-warm-cap-test-seam.md) |  | 31m<br>29m | claude, creel, config, stencil |
| T10 | **Burler fixer: commit only its own paths and gate the repository-wide guards** | [`fixer-commit-staged-sweep`](design-fixer-commit-staged-sweep.md) |  | 31m<br>29m | burler, gate, stencil |
