# P0 Root: entries under no project

Rendered 2026-12-18 15:53 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Chain tasks on the paths they change, not on a shared module label**<br>• Tasks record the paths they change; the sibling notice and the chaining rule compare paths, so tasks in the same module but different packages run in parallel | [`deps-by-touched-paths`](design-deps-by-touched-paths.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | board, stencil |
| T23 | **Gate fixes in gatecli: silent nested module under scoper none, extensionless renames, farm-lost test race** | [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md) | darn · solid | landing · Finalize | neve | `B [2]` | 9h<br>1h | gate, parsers, testkit, farm |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | landing · Finalize | neve | `A [1]` | 1d<br>1h | dobby, loom |
| T36 | **Let a run session set the profile of a task it files on a sandbox hub**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) | darn | landing · Finalize | neve | `B [2]` | 1d<br>1h | board |
| T44 | **State the calls on a run once** | [`stencil-shared-run-calls`](design-stencil-shared-run-calls.md) | darn | landing · Finalize | neve | `B [2]` | 1d<br>1d | stencil, orch |

## Layer A (8)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Ending a run held at a writer question hangs** | [`abandon-held-run-hangs`](design-abandon-held-run-hangs.md) | darn · solid | T34 |  |  | 9h<br>4h | fabric, batten |
| T6 | **PATTERN.md sits at its headroom line, so every new entry stalls a run**<br>• Two runs on 2026-12-18 each had to ask the orch which PATTERN entries to shorten before adding one | [`pattern-md-at-headroom`](design-pattern-md-at-headroom.md) | darn · light | T17 |  |  | 2h<br>2h | pattern, lint |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T17<br>T44 |  |  | 1d<br>1h | heddle, docs |
| T32 | **Package costs differ by host through VCS stamping**<br>• Septim builds stamp VCS info and run git, so lymbin costs 20/12 there against 8/0 on Neve | [`farm-vcs-stamp-cost-split`](design-farm-vcs-stamp-cost-split.md) | darn · light | T23 |  |  | 8h<br>1h | gate, farm, testkit |
| T33 | **Intake caps a flood of untrusted issues**<br>• Thousands of untrusted GitHub issues would slow every timed intake and fill the agent prompt | [`intake-untrusted-flood`](design-intake-untrusted-flood.md) | darn · light | T36 |  |  | 8h<br>1h | board |
| T46 | **Gates skip tiers, so a broken guard or never-passing test surfaces only in the review fix round** | [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md) | darn · solid | T23<br>T27 |  |  | 9h<br>1h | gate, burler, loom |
| T51 | **An operator step an agent asks for reaches the operator**<br>• The answerer told a writer to wait for a tenter approval and nothing reached the operator for 30 minutes | [`answerer-swallows-operator-step`](design-answerer-swallows-operator-step.md) | darn · solid | T44 |  |  | 8h<br>1h | orch, tender |
| T55 | **A triage line the dobby starts on a live triage strand can go undelivered**<br>• After a beam stop and start, the triage agent idled with an empty line while the dobby counted it running. | [`triage-line-undelivered`](design-triage-line-undelivered.md) | darn · light | T27<br>T29 |  |  | 5h<br>1h | dobby |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Runs a beam stop ended stay halted under the next dobby**<br>• After lym beam stop and start, eleven runs stood halted with loop-ended-by-lym and a hand-run way forward. | [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md) | darn · light | T55 |  |  | 5h<br>1h | dobby |
| T45 | **Webster fixes: cold fixer edit committed apart, Weave batch skew classed build-skew** | [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md) | darn · solid | T46 |  |  | 9h<br>1h | gate, loom, webster, shed |

## Layer C (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T1<br>T23 |  |  | 1d<br>1h | farm, cleanup |
| T8 | **The dobby drives its runs in its own process, not one batten process each**<br>• Twenty lym batten run processes at 300 MB each filled the dobby scope; drive runs as goroutines instead. | [`dobby-runs-in-process`](design-dobby-runs-in-process.md) | darn · solid | T4 |  |  | 5h<br>5h | dobby, batten |
| T10 | **A cost-baseline stop at Code-Burler-Fix loops instead of naming the baseline raise**<br>• A Fix verify failing only on a cost baseline reruns review and fix rounds and halts with misleading ways forward | [`burler-fix-rerun-no-review`](design-burler-fix-rerun-no-review.md) | darn · solid | T45 |  |  | 3h<br>1h | burler, shed, gate |
| T14 | **CardPackages lists a path written then removed within one gated card set** | [`planparser-exten-followup-8869ec`](design-planparser-exten-followup-8869ec.md) | darn · light | T45 |  |  | 1h<br>1h | loom |

## Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **circling continue refuses at the hard cap although an extra-round grant is on record**<br>• A recorded hard-cap grant does not open lym loom circling continue at the hard cap | [`circling-continue-ignores-grant`](design-circling-continue-ignores-grant.md) | darn · light | T10<br>T14 |  |  | 43m<br>42m | loom, burler |
| T20 | **Gate placement ignores host load and a farm stuck in trim**<br>• A loaded Neve wins a whole-tree run over a farm that waits a few minutes for cache trim | [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md) | darn · solid | T3<br>T46 |  |  | 8h<br>1h | gate, farm |

## Layer E (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The round check misses cards an amendment names without zero padding**<br>• namedByAmendment matches a padded file stem or bare slug, so 6-… and 9-… names in amending entries do not match cards 1 to 9 | [`round-check-unpadded-card-names`](design-round-check-unpadded-card-names.md) | darn · light | T13 |  |  | 43m<br>42m | burler, parsers |
| T31 | **Run-watch forwards an escalation the arbiter already settled** | [`run-watch-stale-escalation`](design-run-watch-stale-escalation.md) | darn · light | T52 |  |  | 4h<br>1h | dobby, arbiter |
| T53 | **Landing and darn-write gate stop runs on CPU cost baseline findings that look like host noise** | [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md) | darn · solid | T20<br>T10 |  |  | 5h<br>1h | gate, landing, dobby, farm |

## Layer F (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Farm gate runs skip tests that fail on the local machine, so failures pass unnoticed** | [`farm-skipped-tests-hide-failures`](design-farm-skipped-tests-hide-failures.md) | darn · solid | T53 |  |  | 4h<br>1h | gate, farm |
| T15 | **The dobby stops scheduling when a deferred board push leaves the board ahead of origin**<br>• A held board lock defers a board push; the dobby catch-up and batten run then refuse until someone runs lym board sync by hand | [`dobby-catchup-board-ahead`](design-dobby-catchup-board-ahead.md) | darn · light | T36<br>T27<br>T29<br>T33<br>T52<br>T53<br>T55<br>T4<br>T8<br>T34<br>T31<br>T12 |  |  | 1h<br>1h | dobby, board |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Failures present before code review surface only when the fixer's gate runs** | [`bouncer-gate-misses-guards`](design-bouncer-gate-misses-guards.md) | darn · light | T23<br>T46<br>T45<br>T20<br>T32<br>T53<br>T9<br>T10<br>T13<br>T16 |  |  | 11m<br>9m | gate, burler |

## Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Code-Burler-Fix fails with 'round 1 has no accepted review' after a stuck Code-Burler-Review routed to it** | [`burler-fix-no-accepted-review`](design-burler-fix-no-accepted-review.md) | darn · light | T46<br>T45<br>T10<br>T13<br>T16<br>T11 |  |  | 11m<br>9m | burler, shed |

## Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **Code-burler-fix gate lints no comments, so lint-comments refusals cost extra gate runs** | [`burler-fix-gate-no-comment-lint`](design-burler-fix-gate-no-comment-lint.md) | darn · light | T23<br>T46<br>T45<br>T20<br>T32<br>T53<br>T9<br>T10<br>T6<br>T13<br>T16<br>T11<br>T18 |  |  | 10m<br>9m | gate, burler, lint |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | `draft` **TestTypingLag fails: reed status-format lines hold no #() job** | [`typing-lag-no-status-job`](design-typing-lag-no-status-job.md) | darn · light | T23<br>T2<br>T32 |  |  | 0m<br>0m | reed, testkit |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>3d | codex, shuttle |
