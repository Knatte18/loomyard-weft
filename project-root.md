# P0 Root: entries under no project

Rendered 2026-12-18 16:47 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (7)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Ending a run held at a writer question hangs** | [`abandon-held-run-hangs`](design-abandon-held-run-hangs.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 9h<br>5h | fabric, batten |
| T10 | **A cost-baseline stop at Code-Burler-Fix loops instead of naming the baseline raise**<br>• A Fix verify failing only on a cost baseline reruns review and fix rounds and halts with misleading ways forward | [`burler-fix-rerun-no-review`](design-burler-fix-rerun-no-review.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 4h<br>31m | burler, shed, gate |
| T31 | **Run-watch forwards an escalation the arbiter already settled** | [`run-watch-stale-escalation`](design-run-watch-stale-escalation.md) | darn · light | Darn-Write | neve | `A [1]` | 5h<br>31m | dobby, arbiter |
| T46 | **Gates skip tiers, so a broken guard or never-passing test surfaces only in the review fix round** | [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 10h<br>2h | gate, burler, loom |
| T51 | **An operator step an agent asks for reaches the operator**<br>• The answerer told a writer to wait for a tenter approval and nothing reached the operator for 30 minutes | [`answerer-swallows-operator-step`](design-answerer-swallows-operator-step.md) | darn · solid | landing · Finalize | neve | `A [1]` | 9h<br>2h | orch, tender |
| T53 | **Landing and darn-write gate stop runs on CPU cost baseline findings that look like host noise** | [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 6h<br>31m | gate, landing, dobby, farm |
| T55 | **A triage line the dobby starts on a live triage strand can go undelivered**<br>• After a beam stop and start, the triage agent idled with an empty line while the dobby counted it running. | [`triage-line-undelivered`](design-triage-line-undelivered.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 6h<br>2h | dobby |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T45 | **Webster fixes: cold fixer edit committed apart, Weave batch skew classed build-skew** | [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md) | darn · solid |  | 1 |  | 10h<br>0m | gate, loom, webster, shed |

## Layer A (6)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Runs a beam stop ended stay halted under the next dobby**<br>• After lym beam stop and start, eleven runs stood halted with loop-ended-by-lym and a hand-run way forward. | [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md) | darn · light | T55 |  |  | 6h<br>2h | dobby |
| T6 | **PATTERN.md sits at its headroom line, so every new entry stalls a run**<br>• Two runs on 2026-12-18 each had to ask the orch which PATTERN entries to shorten before adding one | [`pattern-md-at-headroom`](design-pattern-md-at-headroom.md) | darn · light | T17 |  |  | 3h<br>3h | pattern, lint |
| T9 | **Farm gate runs skip tests that fail on the local machine, so failures pass unnoticed** | [`farm-skipped-tests-hide-failures`](design-farm-skipped-tests-hide-failures.md) | darn · solid | T53 |  |  | 5h<br>2h | gate, farm |
| T14 | **CardPackages lists a path written then removed within one gated card set** | [`planparser-exten-followup-8869ec`](design-planparser-exten-followup-8869ec.md) | darn · light | T45 |  |  | 2h<br>2h | loom |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T17 |  |  | 1d<br>2h | heddle, docs |
| T25 | **TestTypingLag fails: reed status-format lines hold no #() job** | [`typing-lag-no-status-job`](design-typing-lag-no-status-job.md) | darn · light | T2 |  |  | 54m<br>53m | reed, testkit |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **The dobby drives its runs in its own process, not one batten process each**<br>• Twenty lym batten run processes at 300 MB each filled the dobby scope; drive runs as goroutines instead. | [`dobby-runs-in-process`](design-dobby-runs-in-process.md) | darn · solid | T4 |  |  | 5h<br>5h | dobby, batten |
| T13 | **circling continue refuses at the hard cap although an extra-round grant is on record**<br>• A recorded hard-cap grant does not open lym loom circling continue at the hard cap | [`circling-continue-ignores-grant`](design-circling-continue-ignores-grant.md) | darn · light | T10<br>T14 |  |  | 1h<br>1h | loom, burler |

## Layer C (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T1 |  |  | 1d<br>2h | farm, cleanup |
| T16 | **The round check misses cards an amendment names without zero padding**<br>• namedByAmendment matches a padded file stem or bare slug, so 6-… and 9-… names in amending entries do not match cards 1 to 9 | [`round-check-unpadded-card-names`](design-round-check-unpadded-card-names.md) | darn · light | T13 |  |  | 1h<br>1h | burler, parsers |
| T27 | **Finalize re-halts at the parent lock after each goto/resume the halt note prescribes** | [`finalize-parent-lock-rehalt-loop`](design-finalize-parent-lock-rehalt-loop.md) | darn · solid | T46<br>T45<br>T51<br>T53<br>T14<br>T13 |  |  | 4m<br>2m | landing, tender, loom |

## Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The dobby stops scheduling when a deferred board push leaves the board ahead of origin**<br>• A held board lock defers a board push; the dobby catch-up and batten run then refuse until someone runs lym board sync by hand | [`dobby-catchup-board-ahead`](design-dobby-catchup-board-ahead.md) | darn · light | T52<br>T53<br>T55<br>T4<br>T8<br>T31 |  |  | 2h<br>2h | dobby, board |
| T20 | **Gate placement ignores host load and a farm stuck in trim**<br>• A loaded Neve wins a whole-tree run over a farm that waits a few minutes for cache trim | [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md) | darn · solid | T3<br>T46 |  |  | 9h<br>2h | gate, farm |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Failures present before code review surface only when the fixer's gate runs** | [`bouncer-gate-misses-guards`](design-bouncer-gate-misses-guards.md) | darn · light | T46<br>T45<br>T20<br>T53<br>T9<br>T10<br>T13<br>T16 |  |  | 1h<br>1h | gate, burler |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Code-Burler-Fix fails with 'round 1 has no accepted review' after a stuck Code-Burler-Review routed to it** | [`burler-fix-no-accepted-review`](design-burler-fix-no-accepted-review.md) | darn · light | T46<br>T45<br>T10<br>T13<br>T16<br>T11 |  |  | 1h<br>1h | burler, shed |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **Code-burler-fix gate lints no comments, so lint-comments refusals cost extra gate runs** | [`burler-fix-gate-no-comment-lint`](design-burler-fix-gate-no-comment-lint.md) | darn · light | T46<br>T45<br>T20<br>T53<br>T9<br>T10<br>T6<br>T13<br>T16<br>T11<br>T18 |  |  | 1h<br>1h | gate, burler, lint |

## Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Code-Burler-Fix fails with "round 1 has no accepted review" after a resume from an exhausted bounce budget** | [`burler-fix-no-review-on-resume`](design-burler-fix-no-review-on-resume.md) | darn · light | T46<br>T45<br>T10<br>T13<br>T16<br>T11<br>T18<br>T22 |  |  | 4m<br>2m | burler, shed |

## Bugs (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B3 |  | **Landing and bounce gates halt runs on cost-baseline budget findings for packages the change may not touch** | [`budget-findings-halt-landing`](design-budget-findings-halt-landing.md) | T53 |  | 3m<br>0m | gate, landing, burler, farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>3d | codex, shuttle |
