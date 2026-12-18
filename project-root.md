# P0 Root: entries under no project

Rendered 2026-12-18 11:41 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Burler fixer: guard instruction follows the scoper, and an unbuildable design finding goes to the parent** | [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md) | darn · solid | Darn-Write | neve | `A [1]` | 1d<br>1d | gate, burler, shed |
| T42 | **State the rules writers and reviewers share once** | [`stencil-shared-review-rules`](design-stencil-shared-review-rules.md) | darn | Code-Burler-Review | neve | `B [2]` | 20h<br>20h | stencil |
| T56 | **The dobby runs in the orch pane scope, is OOM-killed with it, and nobody restarts it**<br>• A dobby started from the orch pane shares its 8 GiB cap with every batten run; at 09:20 the kernel killed it and the queue stood 2h20m. | [`dobby-death-unnoticed`](design-dobby-death-unnoticed.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1h<br>55m | dobby, orch |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T43 | **State the rules for changing code once** | [`stencil-shared-code-rules`](design-stencil-shared-code-rules.md) | darn | T42 |  |  | 20h<br>20h | stencil, arbiter |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T16<br>T17 |  |  | 1d<br>20h | heddle, docs |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Arras release refusal names a motif upsert the motif rule refuses**<br>• The way forward in checkArrasReleases omits motif_reason, so a bug or enhancement task following it is refused | [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md) | darn · light | T24<br>T25<br>T26 |  |  | 1d<br>1d | board |
| T44 | **State the calls on a run once** | [`stencil-shared-run-calls`](design-stencil-shared-run-calls.md) | darn | T43<br>T26 |  |  | 20h<br>20h | stencil, orch |

## Layer D (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T7<br>T1<br>T16<br>T17 |  |  | 20h<br>20h | farm, cleanup |
| T5 | **Ending a run held at a writer question hangs** | [`abandon-held-run-hangs`](design-abandon-held-run-hangs.md) | darn · solid | T24<br>T34 |  |  | 4h<br>45m | fabric, batten |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | T13<br>T24<br>T25<br>T26 |  |  | 1d<br>1d | dobby, loom |
| T36 | **Let a run session set the profile of a task it files on a sandbox hub**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) | darn | T24<br>T25<br>T26<br>T18 |  |  | 1d<br>5h | board |
| T51 | **An operator step an agent asks for reaches the operator**<br>• The answerer told a writer to wait for a tenter approval and nothing reached the operator for 30 minutes | [`answerer-swallows-operator-step`](design-answerer-swallows-operator-step.md) | darn · solid | T13<br>T25<br>T26<br>T44 |  |  | 3h<br>3h | orch, tender |

## Layer E (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Count an extensionless card target for its parent directory**<br>• planparser lists an extensionless data file in a card target as a Go package, so the card verify gate fails on it. | [`planparser-extensionless-targets`](design-planparser-extensionless-targets.md) | darn · light | T27<br>T48 |  |  | 21h<br>4h | loom |
| T23 | **Gate fixes in gatecli: silent nested module under scoper none, extensionless renames, farm-lost test race** | [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md) | darn · solid | T30<br>T6<br>T48<br>T34<br>T7<br>T1<br>T16<br>T17<br>T3 |  |  | 5h<br>45m | gate, parsers, testkit, farm |
| T33 | **Intake caps a flood of untrusted issues**<br>• Thousands of untrusted GitHub issues would slow every timed intake and fill the agent prompt | [`intake-untrusted-flood`](design-intake-untrusted-flood.md) | darn · light | T36<br>T24<br>T25<br>T26<br>T18 |  |  | 4h<br>4h | board |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T46 | **Gates skip tiers, so a broken guard or never-passing test surfaces only in the review fix round** | [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md) | darn · solid | T30<br>T6<br>T48<br>T34<br>T27<br>T11<br>T23 |  |  | 5h<br>45m | gate, burler, loom |

## Layer G (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T45 | **Webster fixes: cold fixer edit committed apart, Weave batch skew classed build-skew** | [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md) | darn · solid | T30<br>T6<br>T48<br>T34<br>T27<br>T11<br>T23<br>T46 |  |  | 5h<br>45m | gate, loom, webster, shed |
| T47 | **Fork git guard reads quoted-heredoc data as a git command and fails the review round** | [`fork-git-guard-heredoc-data`](design-fork-git-guard-heredoc-data.md) | darn · light | T30<br>T46 |  |  | 5h<br>5h | process, burler |

## Layer H (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Gate placement ignores host load and a farm stuck in trim**<br>• A loaded Neve wins a whole-tree run over a farm that waits a few minutes for cache trim | [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md) | darn · solid | T7<br>T1<br>T16<br>T17<br>T30<br>T6<br>T3<br>T34<br>T23<br>T46<br>T45 |  |  | 4h<br>45m | gate, farm |
| T54 | **Burler fork audit fails a run on a push to a bare repository the fork created in the same command** | [`burler-fork-audit-bare-repo-push`](design-burler-fork-audit-bare-repo-push.md) | darn · light | T30<br>T46<br>T47 |  |  | 1h<br>57m | burler, process |

## Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Package costs differ by host through VCS stamping**<br>• Septim builds stamp VCS info and run git, so lymbin costs 20/12 there against 8/0 on Neve | [`farm-vcs-stamp-cost-split`](design-farm-vcs-stamp-cost-split.md) | darn · light | T7<br>T1<br>T16<br>T17<br>T30<br>T6<br>T3<br>T34<br>T23<br>T46<br>T45<br>T2<br>T20 |  |  | 4h<br>45m | gate, farm, testkit |

## Layer J (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T53 | **Landing and darn-write gate stop runs on CPU cost baseline findings that look like host noise** | [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md) | darn · solid | T13<br>T24<br>T25<br>T26<br>T27<br>T29<br>T30<br>T6<br>T34<br>T23<br>T46<br>T45<br>T28<br>T20<br>T32 |  |  | 1h<br>45m | gate, landing, dobby |

## Layer K (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T55 | **A triage line the dobby starts on a live triage strand can go undelivered**<br>• After a beam stop and start, the triage agent idled with an empty line while the dobby counted it running. | [`triage-line-undelivered`](design-triage-line-undelivered.md) | darn · light | T13<br>T24<br>T25<br>T26<br>T27<br>T29<br>T53 |  |  | 57m<br>56m | dobby |

## Layer L (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Runs a beam stop ended stay halted under the next dobby**<br>• After lym beam stop and start, eleven runs stood halted with loop-ended-by-lym and a hand-run way forward. | [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md) | darn · light | T13<br>T24<br>T25<br>T26<br>T27<br>T29<br>T56<br>T53<br>T55 |  |  | 54m<br>54m | dobby |

## Layer M (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **The dobby drives its runs in its own process, not one batten process each**<br>• Twenty lym batten run processes at 300 MB each filled the dobby scope; drive runs as goroutines instead. | [`dobby-runs-in-process`](design-dobby-runs-in-process.md) | darn · solid | T56<br>T4 |  |  | 48m<br>47m | dobby, batten |

## Layer O (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **Run-watch forwards an escalation the arbiter already settled** | [`run-watch-stale-escalation`](design-run-watch-stale-escalation.md) | darn · light | T13<br>T24<br>T25<br>T26<br>T27<br>T29<br>T43<br>T52<br>T56<br>T53<br>T55<br>T4<br>T8 |  |  | 17m<br>16m | dobby, arbiter |

## Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Farm gate runs skip tests that fail on the local machine, so failures pass unnoticed** | [`farm-skipped-tests-hide-failures`](design-farm-skipped-tests-hide-failures.md) |  | 1m<br>1m | gate, farm |
| B3 |  | **lym gate test refuses --tier tier2 and a repeat call carries the earlier pass** | [`gate-tier-spelling-carried-pass`](design-gate-tier-spelling-carried-pass.md) |  | 1m<br>1m | gate |
| B4 |  | **Gate budget findings fail runs whose tests all pass, on packages the change barely touches** | [`gate-budget-findings-fail-runs`](design-gate-budget-findings-fail-runs.md) |  | 1m<br>1m | gate, landing, farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>3d | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **Decide how a tented .NET build gets its worker-node pipe and NuGet reads** | [`tenting-dotnet-e100cd-decisions`](design-tenting-dotnet-e100cd-decisions.md) |  | 3h<br>3h |  |
