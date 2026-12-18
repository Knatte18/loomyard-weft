# P0 Root: entries under no project

Rendered 2026-12-18 18:16 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Runs a beam stop ended stay halted under the next dobby**<br>• After lym beam stop and start, eleven runs stood halted with loop-ended-by-lym and a hand-run way forward. | [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md) | darn · light | Describe | neve | `A [1]` | 7h<br>4h | dobby |
| T13 | **circling continue refuses at the hard cap although an extra-round grant is on record**<br>• A recorded hard-cap grant does not open lym loom circling continue at the hard cap | [`circling-continue-ignores-grant`](design-circling-continue-ignores-grant.md) | darn · light | landing · Finalize | neve | `B [2]` | 3h<br>1h | loom, burler |
| T25 | **TestTypingLag fails: reed status-format lines hold no #() job** | [`typing-lag-no-status-job`](design-typing-lag-no-status-job.md) | darn · light | landing · Finalize | neve | `B [2]` | 2h<br>1h | reed, testkit |
| T27 | **Finalize re-halts at the parent lock after each goto/resume the halt note prescribes** | [`finalize-parent-lock-rehalt-loop`](design-finalize-parent-lock-rehalt-loop.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1h<br>1h | landing, tender, loom |

## Layer A (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **PATTERN.md sits at its headroom line, so every new entry stalls a run**<br>• Two runs on 2026-12-18 each had to ask the orch which PATTERN entries to shorten before adding one | [`pattern-md-at-headroom`](design-pattern-md-at-headroom.md) | darn · light | T17 |  |  | 4h<br>4h | pattern, lint |
| T8 | **The dobby drives its runs in its own process, not one batten process each**<br>• Twenty lym batten run processes at 300 MB each filled the dobby scope; drive runs as goroutines instead. | [`dobby-runs-in-process`](design-dobby-runs-in-process.md) | darn · solid | T4 |  |  | 7h<br>7h | dobby, batten |
| T16 | **The round check misses cards an amendment names without zero padding**<br>• namedByAmendment matches a padded file stem or bare slug, so 6-… and 9-… names in amending entries do not match cards 1 to 9 | [`round-check-unpadded-card-names`](design-round-check-unpadded-card-names.md) | darn · light | T13 |  |  | 3h<br>3h | burler, parsers |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T17 |  |  | 1d<br>4h | heddle, docs |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T1 |  |  | 1d<br>4h | farm, cleanup |
| T15 | **The dobby stops scheduling when a deferred board push leaves the board ahead of origin**<br>• A held board lock defers a board push; the dobby catch-up and batten run then refuse until someone runs lym board sync by hand | [`dobby-catchup-board-ahead`](design-dobby-catchup-board-ahead.md) | darn · light | T52<br>T4<br>T8 |  |  | 3h<br>3h | dobby, board |

## Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Teardown archive fails when gitrepo reads a ref file mid-write**<br>• gitrepo branch listing fails on a ref file that is empty for a moment, which halts a remote teardown | [`gitrepo-empty-ref-race`](design-gitrepo-empty-ref-race.md) | darn · light | T3 |  |  | 2m<br>1m | git, cleanup |
| T20 | **Gate placement ignores host load and a farm stuck in trim**<br>• A loaded Neve wins a whole-tree run over a farm that waits a few minutes for cache trim | [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md) | darn · solid | T3 |  |  | 10h<br>4h | gate, farm |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Failures present before code review surface only when the fixer's gate runs** | [`bouncer-gate-misses-guards`](design-bouncer-gate-misses-guards.md) | darn · light | T20<br>T13<br>T16 |  |  | 2h<br>2h | gate, burler |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Code-Burler-Fix fails with 'round 1 has no accepted review' after a stuck Code-Burler-Review routed to it** | [`burler-fix-no-accepted-review`](design-burler-fix-no-accepted-review.md) | darn · light | T13<br>T16<br>T11 |  |  | 2h<br>2h | burler, shed |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **Code-burler-fix gate lints no comments, so lint-comments refusals cost extra gate runs** | [`burler-fix-gate-no-comment-lint`](design-burler-fix-gate-no-comment-lint.md) | darn · light | T20<br>T6<br>T13<br>T16<br>T11<br>T18 |  |  | 2h<br>2h | gate, burler, lint |

## Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Code-Burler-Fix fails with "round 1 has no accepted review" after a resume from an exhausted bounce budget** | [`burler-fix-no-review-on-resume`](design-burler-fix-no-review-on-resume.md) | darn · light | T16<br>T11<br>T18<br>T22 |  |  | 1h<br>1h | burler, shed |

## Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Landing and bounce gates halt runs on cost-baseline budget findings for packages the change may not touch** | [`budget-findings-halt-landing`](design-budget-findings-halt-landing.md) | darn · solid | T7<br>T1<br>T17<br>T3<br>T20<br>T21<br>T13<br>T16<br>T11<br>T18<br>T22<br>T27<br>T28 |  |  | 1h<br>31m | gate, landing, burler, farm |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **Dobby resumes a run already failed by a beam stop's resumable end** | [`beam-stop-strand-followup-637556`](design-beam-stop-strand-followup-637556.md) | darn · light | T52<br>T4<br>T8<br>T15 |  |  | 0m<br>0m | dobby |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>3d | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Keep one board entry per recurring friction, with a count of the runs it stopped**<br>• Fold a repeat stop into its open entry by lym code and count it, so recurring friction shows on the board | [`recurring-friction-one-entry`](design-recurring-friction-one-entry.md) |  | 1h<br>1h | board, selfreport, dobby |
