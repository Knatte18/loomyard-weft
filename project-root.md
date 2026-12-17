# P0 Root: entries under no project

Rendered 2026-12-17 15:21 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **4** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **A stuck tented writer or gate fixer is not recovered by a revive**<br>• A fixer blocked on a draft in its input box and a writer with an unanswered question were not recovered | [`tented-stuck-writer-no-revive`](design-tented-stuck-writer-no-revive.md) | darn · light | landing · Finalize | neve | `B [2]` | 8h<br>7h |  |
| T28 | **Intake trusts the operator's other GitHub accounts listed in hub config**<br>• `beam: land_notice on` | [`intake-trusted-logins`](design-intake-trusted-logins.md) | darn · light | landing · Finalize | neve | `B [2]` | 7h<br>7h | board, config |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Make a self-driven beam root-driven again**<br>• The reverse of lym adopt: stop the beam dobby and orch and hand its tasks to the dobby above. | [`beam-to-root-driven`](design-beam-to-root-driven.md) | darn · solid |  | 3 |  | 3h<br>3h | dobby, orch, cli |
| T21 | **Find why dotnet restore and build fail inside a tent on the C# hub**<br>• Research: name what the tent refuses a dotnet build on cs and the smallest grant that cures it, with no policy change. | [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md) | darn · research |  | 5 |  | 8h<br>1h | dotnet |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **lym shuttle run has no --skill, so a hand-started session loses every plugin**<br>• With claude.session_scope on, a session started by lym shuttle run preloads no skill, so every plugin is off | [`shuttle-run-no-skill-flag`](design-shuttle-run-no-skill-flag.md) | darn · light | T4 |  |  | 6h<br>6h | shuttle |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Raddle filing line claims a parked task when none is** | [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md) | darn · light | T4<br>T10 |  |  | 7h<br>7h | loom |
| T30 | **Burler fixer: guard instruction follows the scoper, and an unbuildable design finding goes to the parent** | [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md) | darn · solid | T15<br>T4<br>T10 |  |  | 7h<br>7h | gate, burler, shed |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **tenter namespaces probe survives a replaced binary** | [`tenting-approved-followup-6eea60`](design-tenting-approved-followup-6eea60.md) | darn · light | T4<br>T8<br>T31 |  |  | 58m<br>58m | shuttle |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T16<br>T17 |  |  | 18h<br>0m | heddle, docs |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Arras release refusal names a motif upsert the motif rule refuses**<br>• The way forward in checkArrasReleases omits motif_reason, so a bug or enhancement task following it is refused | [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md) | darn · light | T10<br>T24<br>T25<br>T26<br>T28 |  |  | 7h<br>7h | board |

## Layer F (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T7<br>T1<br>T15<br>T16<br>T17<br>T34 |  |  | 16m<br>16m | farm, cleanup |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T12 |  |  | 7h<br>7h | dobby, loom |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Count an extensionless card target for its parent directory**<br>• planparser lists an extensionless data file in a card target as a Go package, so the card verify gate fails on it. | [`planparser-extensionless-targets`](design-planparser-extensionless-targets.md) | darn · light | T4<br>T10<br>T12<br>T27<br>T5 |  |  | 1h<br>1h | loom |

## Draft (7)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Let the listing hub orch run lym drift defer on a sandbox hub**<br>• A run session of a listing hub is admitted, tented or not; the orch stays refused | [`drift-defer-parent-only`](design-drift-defer-parent-only.md) | darn |  |  |  | 8h<br>1m | drift |
| T36 | `draft` **Let a run session set the profile of a task it files on a sandbox hub**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) | darn |  |  |  | 8h<br>1m | board |
| T40 | `draft` **Settle the stencil texts that disagree and guard against new copies** | [`stencil-repeats-settle`](design-stencil-repeats-settle.md) | darn |  |  |  | 0m<br>0m | stencil, pattern |
| T41 | `draft` **Let every stencil include a fragment** | [`stencil-fragment-includes`](design-stencil-fragment-includes.md) | darn | T40 |  |  | 0m<br>0m | stencil |
| T42 | `draft` **State the rules writers and reviewers share once** | [`stencil-shared-review-rules`](design-stencil-shared-review-rules.md) | darn | T41 |  |  | 0m<br>0m | stencil |
| T43 | `draft` **State the rules for changing code once** | [`stencil-shared-code-rules`](design-stencil-shared-code-rules.md) | darn | T42 |  |  | 0m<br>0m | stencil, arbiter |
| T44 | `draft` **State the calls on a run once** | [`stencil-shared-run-calls`](design-stencil-shared-run-calls.md) | darn | T43<br>T26 |  |  | 0m<br>0m | stencil, orch |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Rerun step 3 of the tenter trial on cs and sbone** | [`trial-step3-rerun-cs-sbone`](design-trial-step3-rerun-cs-sbone.md) | T21 |  | 1m<br>1m |  |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 11d<br>2d | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F3 |  | **Decisions from the study of instructions stated more than once**<br>• Five open calls and six tasks from docs/research/one-instruction-per-job.md | [`one-instruction-178ec6-decisions`](design-one-instruction-178ec6-decisions.md) |  | 7h<br>3h | stencil, orch, heddle, pattern |
