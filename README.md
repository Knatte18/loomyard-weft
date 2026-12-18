# Board

Rendered 2026-12-18 20:15 UTC; every age below is as of then.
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
| Re-login | `A [1]` 11d 23h left, until Dec 30 19:48 UTC; `B [2]` 9d 13h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (3)

[`peer-machines`](design-peer-machines.md) · Age 3d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send creel machine mail over peer links when one reaches the machine, with the Slack relay as fallback** | [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 2d<br>58m | creel, farm |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Creel machine mail over a peer link without Slack** | [`creel-machine-ma-followup-2b2ddd`](design-creel-machine-ma-followup-2b2ddd.md) | motif |  |  |  | 1m<br>0m | creel, farm |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) |  | 2d<br>1h | farm, gate |

## [P2 Make the gates fast again](project-gate-speed.md) (3)

[`gate-speed`](design-gate-speed.md) · Age 1d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T24 | **Broker smoke test fails under heavy load on its 3 s keep-warm cap** | [`creel-broker-smoke-load-flake`](design-creel-broker-smoke-load-flake.md) | darn · light | T1 |  |  | 4h<br>4h | creel, testkit |
| T52 | **Skip probe passes for llm-driven running and spent-halted children** | [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md) | darn · solid | T8 |  |  | 11h<br>6h | dobby, batten |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 11h<br>1h | dobby, batten |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (2)

`unattended-nights` · Age 1d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Keep a farm's running release the caller does not hold** | [`farm-release-swa-followup-73d2f5`](design-farm-release-swa-followup-73d2f5.md) | darn · solid | landing · Finalize | neve | `B [2]` | 12h<br>58m | farm, deploy |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: keep the farm up overnight with no one watching**<br>• On Septim: pause Windows updates, start WSL at boot, give WSL 32 GB | [`septim-unattended-setup`](design-septim-unattended-setup.md) |  | 1d<br>1h | farm |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Rerun step 3 of the tenter trial on cs and sbone** | [`trial-step3-rerun-cs-sbone`](design-trial-step3-rerun-cs-sbone.md) | darn · driver | landing · Finalize | neve | `A [1]` | 1d<br>30m |  |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **One tent policy for every language: per-hub agent cache, row tent settings, home toolchains and the tenter release after v0.13.0** | [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md)<br>[Sketch](decision-tent-policy-agent-cache.md) | arras · solid | T2 |  |  | 34m<br>28m | shuttle, cwd, gate, codex, docs |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | `draft` **Every tented start is refused: the write probe counts the private home as the host**<br>• On tenter v0.13.0 the start check reports ~/.local/state/lym/git-shim as writable, though the write lands in the private tmpfs home | [`tent-probe-private-home`](design-tent-probe-private-home.md) | darn · solid |  |  |  | 18m<br>8m | shuttle |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **Rerun tenter trial step 3 once the write probe is fixed**<br>• Step 3 is still red on cs and sbone; lyt has tenting off | [`trial-step3-rer-1b9c97-decisions`](design-trial-step3-rer-1b9c97-decisions.md) | T4<br>T16 |  | 17m<br>16m |  |

## [P0 Root: entries under no project](project-root.md) (19)

Owner `neve`

### Running (7)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1d<br>57m | farm, cleanup |
| T8 | **The dobby drives its runs in its own process, not one batten process each**<br>• Twenty lym batten run processes at 300 MB each filled the dobby scope; drive runs as goroutines instead. | [`dobby-runs-in-process`](design-dobby-runs-in-process.md) | darn · solid | landing · Finalize | neve | `A [1]` | 9h<br>9h | dobby, batten |
| T10 | **Halt note flattens the stop report and cuts the log tail mid-line** | [`halt-note-flattens-stop-report`](design-halt-note-flattens-stop-report.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 31m<br>30m | friction |
| T11 | **Failures present before code review surface only when the fixer's gate runs** | [`bouncer-gate-misses-guards`](design-bouncer-gate-misses-guards.md) | darn · light | landing · Finalize | neve | `B [2]` | 4h<br>58m | gate, burler |
| T12 | **Flaky TestStartCapture unreadable-wait-record case in driftengine** | [`flaky-startcapture-wait-record`](design-flaky-startcapture-wait-record.md) | darn · light | landing · Finalize | neve | `A [1]` | 30m<br>30m | drift |
| T20 | **Gate placement ignores host load and a farm stuck in trim**<br>• A loaded Neve wins a whole-tree run over a farm that waits a few minutes for cache trim | [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md) | darn · solid | landing · Finalize | neve | `B [2]` | 12h<br>58m | gate, farm |
| T28 | **Code-Burler-Fix fails with "round 1 has no accepted review" after a resume from an exhausted bounce budget** | [`burler-fix-no-review-on-resume`](design-burler-fix-no-review-on-resume.md) | darn · light | landing · Finalize | neve | `B [2]` | 3h<br>58m | burler, shed |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Teardown archive fails when gitrepo reads a ref file mid-write**<br>• gitrepo branch listing fails on a ref file that is empty for a moment, which halts a remote teardown | [`gitrepo-empty-ref-race`](design-gitrepo-empty-ref-race.md) | darn · light | T3 |  |  | 2h<br>2h | git, cleanup |
| T22 | **Code-burler-fix gate lints no comments, so lint-comments refusals cost extra gate runs** | [`burler-fix-gate-no-comment-lint`](design-burler-fix-gate-no-comment-lint.md) | darn · light | T20<br>T11 |  |  | 4h<br>58m | gate, burler, lint |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Landing and bounce gates halt runs on cost-baseline budget findings for packages the change may not touch** | [`budget-findings-halt-landing`](design-budget-findings-halt-landing.md) | darn · solid | T3<br>T11<br>T22 |  |  | 3h<br>29m | gate, landing, burler, farm, shed |
| T15 | **The dobby stops scheduling when a deferred board push leaves the board ahead of origin**<br>• A held board lock defers a board push; the dobby catch-up and batten run then refuse until someone runs lym board sync by hand | [`dobby-catchup-board-ahead`](design-dobby-catchup-board-ahead.md) | darn · light | T52<br>T8 |  |  | 5h<br>5h | dobby, board |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Raddle proposals refuse a cross-hub depends_on**<br>• raddle-propose finds depends-unknown for a <hub>:<slug> wait the board itself holds | [`raddle-cross-hub-depends`](design-raddle-cross-hub-depends.md) | darn · solid | T15 |  |  | 34m<br>34m | board |
| T9 | **Dobby resumes a run already failed by a beam stop's resumable end** | [`beam-stop-strand-followup-637556`](design-beam-stop-strand-followup-637556.md) | darn · light | T52<br>T8<br>T15 |  |  | 2h<br>1h | dobby |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Hold an in-process pass's network calls under a pause**<br>• No pause holds or marks the git and GitHub calls of a pass the dobby runs in its own process | [`dobby-pass-pause-gate`](design-dobby-pass-pause-gate.md) | darn · solid | T52<br>T8<br>T15<br>T9 |  |  | 23m<br>22m | dobby, tender |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Contain a panic in a goroutine an in-process pass starts**<br>• A panic in a goroutine a pass starts ends the dobby; a recovered pass panic leaves its file locks held | [`dobby-pass-panic-containment`](design-dobby-pass-panic-containment.md) | darn · solid | T52<br>T8<br>T15<br>T9<br>T13 |  |  | 23m<br>22m | dobby, batten |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R3 |  | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Measure a cold restore's sent bytes against session_bytes in each sandbox hub under mode: log | [`cold-restore-sent-bytes`](design-cold-restore-sent-bytes.md) | T6 |  | 34m<br>34m | shuttle |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 12d<br>3d | codex, shuttle |
| E2 |  | **Bound how long a replaced binary holds every pass**<br>• Once a replaced lym binary is seen, no pass starts until every pass in flight ends | [`dobby-reexec-hold-bound`](design-dobby-reexec-hold-bound.md) | T8 |  | 23m<br>23m | dobby |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Keep one board entry per recurring friction, with a count of the runs it stopped**<br>• Fold a repeat stop into its open entry by lym code and count it, so recurring friction shows on the board | [`recurring-friction-one-entry`](design-recurring-friction-one-entry.md) |  | 3h<br>3h | board, selfreport, dobby |
