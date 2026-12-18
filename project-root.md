# P0 Root: entries under no project

Rendered 2026-12-18 07:44 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Find why dotnet restore and build fail inside a tent on the C# hub**<br>• Research: name what the tent refuses a dotnet build on cs and the smallest grant that cures it, with no policy change. | [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md) | darn · research | Darn-Write | neve | `B [2]` | 1d<br>17h | dotnet |
| T40 | **Settle the stencil texts that disagree and guard against new copies** | [`stencil-repeats-settle`](design-stencil-repeats-settle.md) | darn | Darn-Write | neve | `B [2]` | 16h<br>16h | stencil, pattern |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T50 | **A bench never waits for a quiet machine** | [`bench-never-waits-for-quiet`](design-bench-never-waits-for-quiet.md) | darn · speed |  | 1 |  | 39m<br>39m | heddle |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **lym shuttle run has no --skill, so a hand-started session loses every plugin**<br>• With claude.session_scope on, a session started by lym shuttle run preloads no skill, so every plugin is off | [`shuttle-run-no-skill-flag`](design-shuttle-run-no-skill-flag.md) | darn · light | T4 |  |  | 23h<br>23h | shuttle |
| T41 | **Let every stencil include a fragment** | [`stencil-fragment-includes`](design-stencil-fragment-includes.md) | darn | T40 |  |  | 16h<br>16h | stencil |

## Layer B (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Raddle filing line claims a parked task when none is** | [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md) | darn · light | T4<br>T10 |  |  | 23h<br>23h | loom |
| T14 | **Let the listing hub orch run lym drift defer on a sandbox hub**<br>• A run session of a listing hub is admitted, tented or not; the orch stays refused | [`drift-defer-parent-only`](design-drift-defer-parent-only.md) | darn | T10 |  |  | 1d<br>1h | drift |
| T30 | **Burler fixer: guard instruction follows the scoper, and an unbuildable design finding goes to the parent** | [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md) | darn · solid | T15<br>T4<br>T10 |  |  | 23h<br>23h | gate, burler, shed |
| T42 | **State the rules writers and reviewers share once** | [`stencil-shared-review-rules`](design-stencil-shared-review-rules.md) | darn | T41 |  |  | 16h<br>16h | stencil |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Ending a run held at a writer question hangs** | [`abandon-held-run-hangs`](design-abandon-held-run-hangs.md) | darn · solid | T10<br>T24<br>T37 |  |  | 53m<br>49m | fabric, batten |
| T43 | **State the rules for changing code once** | [`stencil-shared-code-rules`](design-stencil-shared-code-rules.md) | darn | T42 |  |  | 16h<br>16h | stencil, arbiter |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T16<br>T17 |  |  | 1d<br>16h | heddle, docs |

## Layer E (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Arras release refusal names a motif upsert the motif rule refuses**<br>• The way forward in checkArrasReleases omits motif_reason, so a bug or enhancement task following it is refused | [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md) | darn · light | T10<br>T24<br>T25<br>T26 |  |  | 23h<br>23h | board |
| T44 | **State the calls on a run once** | [`stencil-shared-run-calls`](design-stencil-shared-run-calls.md) | darn | T43<br>T26 |  |  | 16h<br>16h | stencil, orch |

## Layer F (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T7<br>T1<br>T15<br>T16<br>T17<br>T34 |  |  | 16h<br>16h | farm, cleanup |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T12 |  |  | 23h<br>23h | dobby, loom |
| T36 | **Let a run session set the profile of a task it files on a sandbox hub**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) | darn | T10<br>T24<br>T25<br>T26<br>T18 |  |  | 1d<br>1h | board |

## Layer G (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Count an extensionless card target for its parent directory**<br>• planparser lists an extensionless data file in a card target as a Go package, so the card verify gate fails on it. | [`planparser-extensionless-targets`](design-planparser-extensionless-targets.md) | darn · light | T4<br>T10<br>T12<br>T27<br>T48 |  |  | 17h<br>54m | loom |
| T23 | **Gate fixes in gatecli: silent nested module under scoper none, extensionless renames, farm-lost test race** | [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md) | darn · solid | T15<br>T30<br>T6<br>T48<br>T9<br>T35<br>T37<br>T38<br>T39<br>T7<br>T1<br>T16<br>T17<br>T34<br>T3 |  |  | 1h<br>54m | gate, parsers, testkit, farm |
| T33 | **Intake caps a flood of untrusted issues**<br>• Thousands of untrusted GitHub issues would slow every timed intake and fill the agent prompt | [`intake-untrusted-flood`](design-intake-untrusted-flood.md) | darn · light | T36<br>T10<br>T24<br>T25<br>T26<br>T18 |  |  | 6m<br>5m | board |

## Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T46 | **Gates skip tiers, so a broken guard or never-passing test surfaces only in the review fix round** | [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md) | darn · solid | T15<br>T30<br>T6<br>T48<br>T9<br>T35<br>T37<br>T38<br>T39<br>T4<br>T10<br>T12<br>T27<br>T11<br>T23 |  |  | 1h<br>54m | gate, burler, loom |

## Layer I (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T45 | **Webster fixes: cold fixer edit committed apart, Weave batch skew classed build-skew** | [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md) | darn · solid | T15<br>T30<br>T6<br>T48<br>T9<br>T35<br>T37<br>T38<br>T39<br>T4<br>T10<br>T12<br>T27<br>T11<br>T23<br>T46 |  |  | 1h<br>54m | gate, loom, webster, shed |
| T47 | **Fork git guard reads quoted-heredoc data as a git command and fails the review round** | [`fork-git-guard-heredoc-data`](design-fork-git-guard-heredoc-data.md) | darn · light | T30<br>T46 |  |  | 1h<br>1h | process, burler |

## Layer J (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Gate placement ignores host load and a farm stuck in trim**<br>• A loaded Neve wins a whole-tree run over a farm that waits a few minutes for cache trim | [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md) | darn · solid | T7<br>T1<br>T15<br>T16<br>T17<br>T30<br>T34<br>T6<br>T3<br>T9<br>T35<br>T37<br>T38<br>T39<br>T23<br>T46<br>T45<br>T49 |  |  | 15m<br>13m | gate, farm |

## Layer K (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Package costs differ by host through VCS stamping**<br>• Septim builds stamp VCS info and run git, so lymbin costs 20/12 there against 8/0 on Neve | [`farm-vcs-stamp-cost-split`](design-farm-vcs-stamp-cost-split.md) | darn · light | T7<br>T1<br>T15<br>T16<br>T17<br>T30<br>T34<br>T6<br>T3<br>T9<br>T35<br>T37<br>T38<br>T39<br>T23<br>T46<br>T45<br>T2<br>T49<br>T20 |  |  | 15m<br>14m | gate, farm, testkit |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Approve the NuGet read grants of the C# tent trial**<br>• tenter approve on the trial policy copy of tenting-dotnet-nuget-denied | [`approve-t21-nuget-policy`](design-approve-t21-nuget-policy.md) |  | 0m<br>0m |  |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **An operator step an agent asks for reaches the operator**<br>• The answerer told a writer to wait for a tenter approval and nothing reached the operator for 30 minutes | [`answerer-swallows-operator-step`](design-answerer-swallows-operator-step.md) |  | 0m<br>0m | orch, tender |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 11d<br>2d | codex, shuttle |
