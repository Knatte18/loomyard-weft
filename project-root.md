# P0 Root: entries under no project

Rendered 2026-12-18 06:34 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **4** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Intake trusts the operator's other GitHub accounts listed in hub config**<br>• `beam: land_notice on` | [`intake-trusted-logins`](design-intake-trusted-logins.md) | darn · light | landing · Finalize | neve | `B [2]` | 22h<br>22h | board, config |

## Ready (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Make a self-driven beam root-driven again**<br>• The reverse of lym adopt: stop the beam dobby and orch and hand its tasks to the dobby above. | [`beam-to-root-driven`](design-beam-to-root-driven.md) | darn · solid |  | 2 |  | 19h<br>19h | dobby, orch, cli |
| T21 | **Find why dotnet restore and build fail inside a tent on the C# hub**<br>• Research: name what the tent refuses a dotnet build on cs and the smallest grant that cures it, with no policy change. | [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md) | darn · research |  | 4 |  | 23h<br>16h | dotnet |
| T40 | **Settle the stencil texts that disagree and guard against new copies** | [`stencil-repeats-settle`](design-stencil-repeats-settle.md) | darn |  | 11 |  | 15h<br>15h | stencil, pattern |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **lym shuttle run has no --skill, so a hand-started session loses every plugin**<br>• With claude.session_scope on, a session started by lym shuttle run preloads no skill, so every plugin is off | [`shuttle-run-no-skill-flag`](design-shuttle-run-no-skill-flag.md) | darn · light | T4 |  |  | 22h<br>22h | shuttle |
| T41 | **Let every stencil include a fragment** | [`stencil-fragment-includes`](design-stencil-fragment-includes.md) | darn | T40 |  |  | 15h<br>15h | stencil |

## Layer B (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Raddle filing line claims a parked task when none is** | [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md) | darn · light | T4<br>T10 |  |  | 22h<br>22h | loom |
| T14 | **Let the listing hub orch run lym drift defer on a sandbox hub**<br>• A run session of a listing hub is admitted, tented or not; the orch stays refused | [`drift-defer-parent-only`](design-drift-defer-parent-only.md) | darn | T10 |  |  | 23h<br>2m | drift |
| T30 | **Burler fixer: guard instruction follows the scoper, and an unbuildable design finding goes to the parent** | [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md) | darn · solid | T15<br>T4<br>T10 |  |  | 22h<br>22h | gate, burler, shed |
| T42 | **State the rules writers and reviewers share once** | [`stencil-shared-review-rules`](design-stencil-shared-review-rules.md) | darn | T41 |  |  | 15h<br>15h | stencil |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **tenter namespaces probe survives a replaced binary** | [`tenting-approved-followup-6eea60`](design-tenting-approved-followup-6eea60.md) | darn · light | T4<br>T8<br>T31 |  |  | 16h<br>16h | shuttle |
| T43 | **State the rules for changing code once** | [`stencil-shared-code-rules`](design-stencil-shared-code-rules.md) | darn | T42 |  |  | 15h<br>15h | stencil, arbiter |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T16<br>T17 |  |  | 1d<br>15h | heddle, docs |

## Layer E (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Arras release refusal names a motif upsert the motif rule refuses**<br>• The way forward in checkArrasReleases omits motif_reason, so a bug or enhancement task following it is refused | [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md) | darn · light | T10<br>T24<br>T25<br>T26<br>T28 |  |  | 22h<br>22h | board |
| T44 | **State the calls on a run once** | [`stencil-shared-run-calls`](design-stencil-shared-run-calls.md) | darn | T43<br>T26 |  |  | 15h<br>15h | stencil, orch |

## Layer F (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T7<br>T1<br>T15<br>T16<br>T17<br>T34 |  |  | 15h<br>15h | farm, cleanup |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T12 |  |  | 22h<br>22h | dobby, loom |
| T36 | **Let a run session set the profile of a task it files on a sandbox hub**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) | darn | T10<br>T24<br>T25<br>T26<br>T28<br>T18 |  |  | 23h<br>1m | board |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Count an extensionless card target for its parent directory**<br>• planparser lists an extensionless data file in a card target as a Go package, so the card verify gate fails on it. | [`planparser-extensionless-targets`](design-planparser-extensionless-targets.md) | darn · light | T4<br>T10<br>T12<br>T27<br>T5 |  |  | 16h<br>16h | loom |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Rerun step 3 of the tenter trial on cs and sbone** | [`trial-step3-rerun-cs-sbone`](design-trial-step3-rerun-cs-sbone.md) | T21 |  | 15h<br>15h |  |

## Bugs (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Card gate passes renamed extensionless data files to go test as packages** | [`card-gate-extensionless-renames`](design-card-gate-extensionless-renames.md) |  | 0m<br>0m | gate, webster, parsers |
| B2 |  | **Card gate's cold fixer leaves an edit uncommitted, which lands in the card's commit** | [`cold-fixer-uncommitted-edit`](design-cold-fixer-uncommitted-edit.md) |  | 0m<br>0m | gate, webster |
| B3 |  | **Race in TestPlaceTier_FarmRequestLostWithTheFarm hangs a gate for the tier timeout** | [`place-tier-farm-lost-race`](design-place-tier-farm-lost-race.md) |  | 0m<br>0m | gate, testkit, farm |
| B4 |  | **A build skew inside a Weave batch is classed escalation-to-human, not build-skew** | [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md) |  | 0m<br>0m | loom, webster, shed |
| B5 |  | **Fork git guard reads quoted-heredoc data as a git command and fails the review round** | [`fork-git-guard-heredoc-data`](design-fork-git-guard-heredoc-data.md) |  | 0m<br>0m | process, burler |

## Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 11d<br>2d | codex, shuttle |
| E2 |  | **Scoper none silently skips a nested Go module's tests** | [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md) |  | 1m<br>1m | gate |
| E3 |  | **Gates skip tiers, so a broken guard or never-passing test surfaces only in the review fix round** | [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md) |  | 1m<br>1m | gate, burler, loom |
