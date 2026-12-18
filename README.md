# Board

Rendered 2026-12-18 18:16 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 12d 1h left, until Dec 30 19:48 UTC; `B [2]` 9d 15h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (2)

[`peer-machines`](design-peer-machines.md) · Age 3d · Owner `neve`

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send creel machine mail over peer links when one reaches the machine, with the Slack relay as fallback** | [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md) | darn · solid | T7 |  |  | 1d<br>4h | creel, farm |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | T17 |  | 2d<br>1d | farm, gate |

## [P2 Make the gates fast again](project-gate-speed.md) (4)

[`gate-speed`](design-gate-speed.md) · Age 1d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Fold battencli verb runs that its census shows as its git bulk** | [`battencli-code-share-restructure`](design-battencli-code-share-restructure.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 1h<br>28m | batten, testkit |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T52 | **Skip probe passes for llm-driven running and spent-halted children** | [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md) | darn · solid | T8 |  |  | 9h<br>4h | dobby, batten |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T24 | **Broker smoke test fails under heavy load on its 3 s keep-warm cap** | [`creel-broker-smoke-load-flake`](design-creel-broker-smoke-load-flake.md) | darn · light | T1 |  |  | 2h<br>2h | creel, testkit |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 9h<br>9h | dobby, batten |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (4)

`unattended-nights` · Age 1d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join** | [`peer-service-pairing`](design-peer-service-pairing.md)<br>[Sketch](decision-peer-service-pairing.md) | arras · solid | Code-Burler-Review | neve | `A [1]` | 1d<br>1d | farm, docs, heddle, pattern |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | darn · solid | T17 |  |  | 1d<br>1d | farm, deploy |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Keep a farm's running release the caller does not hold** | [`farm-release-swa-followup-73d2f5`](design-farm-release-swa-followup-73d2f5.md) | darn · solid | T7<br>T1<br>T20 |  |  | 10h<br>4h | farm, deploy |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: keep the farm up overnight with no one watching**<br>• On Septim: pause Windows updates, start WSL at boot, give WSL 48 GB | [`septim-unattended-setup`](design-septim-unattended-setup.md) |  | 1d<br>3h | farm |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Bump the tenter module to v0.12.0: private /tmp and home per start** | [`tenter-bump-v0-12-0`](design-tenter-bump-v0-12-0.md) | darn · light | Darn-Write | neve | `B [2]` | 2h<br>2h | shuttle |
| T26 | **Decide the tent grant design after the tool-cache study**<br>• The study finds the three-kind grant design plausible with named changes; ten findings ask for a decision | [`tent-grants-by-c0d30c-decisions`](design-tent-grants-by-c0d30c-decisions.md) | motif · solid | Discussion-Burler-Review | neve | `A [1]` | 1h<br>1h |  |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Rerun step 3 of the tenter trial on cs and sbone** | [`trial-step3-rerun-cs-sbone`](design-trial-step3-rerun-cs-sbone.md) | T23 |  | 1d<br>2h |  |

## [P0 Root: entries under no project](project-root.md) (20)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Runs a beam stop ended stay halted under the next dobby**<br>• After lym beam stop and start, eleven runs stood halted with loop-ended-by-lym and a hand-run way forward. | [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md) | darn · light | Describe | neve | `A [1]` | 7h<br>4h | dobby |
| T13 | **circling continue refuses at the hard cap although an extra-round grant is on record**<br>• A recorded hard-cap grant does not open lym loom circling continue at the hard cap | [`circling-continue-ignores-grant`](design-circling-continue-ignores-grant.md) | darn · light | landing · Finalize | neve | `B [2]` | 3h<br>1h | loom, burler |
| T25 | **TestTypingLag fails: reed status-format lines hold no #() job** | [`typing-lag-no-status-job`](design-typing-lag-no-status-job.md) | darn · light | landing · Finalize | neve | `B [2]` | 2h<br>1h | reed, testkit |
| T27 | **Finalize re-halts at the parent lock after each goto/resume the halt note prescribes** | [`finalize-parent-lock-rehalt-loop`](design-finalize-parent-lock-rehalt-loop.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1h<br>1h | landing, tender, loom |

### Layer A (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **PATTERN.md sits at its headroom line, so every new entry stalls a run**<br>• Two runs on 2026-12-18 each had to ask the orch which PATTERN entries to shorten before adding one | [`pattern-md-at-headroom`](design-pattern-md-at-headroom.md) | darn · light | T17 |  |  | 4h<br>4h | pattern, lint |
| T8 | **The dobby drives its runs in its own process, not one batten process each**<br>• Twenty lym batten run processes at 300 MB each filled the dobby scope; drive runs as goroutines instead. | [`dobby-runs-in-process`](design-dobby-runs-in-process.md) | darn · solid | T4 |  |  | 7h<br>7h | dobby, batten |
| T16 | **The round check misses cards an amendment names without zero padding**<br>• namedByAmendment matches a padded file stem or bare slug, so 6-… and 9-… names in amending entries do not match cards 1 to 9 | [`round-check-unpadded-card-names`](design-round-check-unpadded-card-names.md) | darn · light | T13 |  |  | 3h<br>3h | burler, parsers |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T17 |  |  | 1d<br>4h | heddle, docs |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T1 |  |  | 1d<br>4h | farm, cleanup |
| T15 | **The dobby stops scheduling when a deferred board push leaves the board ahead of origin**<br>• A held board lock defers a board push; the dobby catch-up and batten run then refuse until someone runs lym board sync by hand | [`dobby-catchup-board-ahead`](design-dobby-catchup-board-ahead.md) | darn · light | T52<br>T4<br>T8 |  |  | 3h<br>3h | dobby, board |

### Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Teardown archive fails when gitrepo reads a ref file mid-write**<br>• gitrepo branch listing fails on a ref file that is empty for a moment, which halts a remote teardown | [`gitrepo-empty-ref-race`](design-gitrepo-empty-ref-race.md) | darn · light | T3 |  |  | 2m<br>1m | git, cleanup |
| T20 | **Gate placement ignores host load and a farm stuck in trim**<br>• A loaded Neve wins a whole-tree run over a farm that waits a few minutes for cache trim | [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md) | darn · solid | T3 |  |  | 10h<br>4h | gate, farm |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Failures present before code review surface only when the fixer's gate runs** | [`bouncer-gate-misses-guards`](design-bouncer-gate-misses-guards.md) | darn · light | T20<br>T13<br>T16 |  |  | 2h<br>2h | gate, burler |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Code-Burler-Fix fails with 'round 1 has no accepted review' after a stuck Code-Burler-Review routed to it** | [`burler-fix-no-accepted-review`](design-burler-fix-no-accepted-review.md) | darn · light | T13<br>T16<br>T11 |  |  | 2h<br>2h | burler, shed |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **Code-burler-fix gate lints no comments, so lint-comments refusals cost extra gate runs** | [`burler-fix-gate-no-comment-lint`](design-burler-fix-gate-no-comment-lint.md) | darn · light | T20<br>T6<br>T13<br>T16<br>T11<br>T18 |  |  | 2h<br>2h | gate, burler, lint |

### Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Code-Burler-Fix fails with "round 1 has no accepted review" after a resume from an exhausted bounce budget** | [`burler-fix-no-review-on-resume`](design-burler-fix-no-review-on-resume.md) | darn · light | T16<br>T11<br>T18<br>T22 |  |  | 1h<br>1h | burler, shed |

### Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Landing and bounce gates halt runs on cost-baseline budget findings for packages the change may not touch** | [`budget-findings-halt-landing`](design-budget-findings-halt-landing.md) | darn · solid | T7<br>T1<br>T17<br>T3<br>T20<br>T21<br>T13<br>T16<br>T11<br>T18<br>T22<br>T27<br>T28 |  |  | 1h<br>31m | gate, landing, burler, farm |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **Dobby resumes a run already failed by a beam stop's resumable end** | [`beam-stop-strand-followup-637556`](design-beam-stop-strand-followup-637556.md) | darn · light | T52<br>T4<br>T8<br>T15 |  |  | 0m<br>0m | dobby |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>3d | codex, shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Keep one board entry per recurring friction, with a count of the runs it stopped**<br>• Fold a repeat stop into its open entry by lym code and count it, so recurring friction shows on the board | [`recurring-friction-one-entry`](design-recurring-friction-one-entry.md) |  | 1h<br>1h | board, selfreport, dobby |
