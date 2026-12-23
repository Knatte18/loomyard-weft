# Board

Rendered 2026-12-23 13:55 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **halts** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **14** | **A** | **auto** | `14` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm** |
| Intake | every `60` min, triage wait `1` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 7d 5h left, until Dec 30 19:48 UTC; `B [2]` 4d 19h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 7d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Peer to peer gate runs with one opt-in per machine, over Tailscale or SSH on the LAN**<br>• Opted-in machines find each other and exchange gate runs by role, with no approval per pair | [`peer-one-opt-in`](design-peer-one-opt-in.md)<br>[Sketch](decision-peer-one-opt-in.md) | raddle | Raddle-Write | neve | `B [2]` | 21h<br>5h | farm, gate |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (2)

`unattended-nights` · Age 6d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 4d<br>3d | dobby, batten |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Driver liveness record kept fresh during a long tool call** | [`dobby-pass-wave-followup-b9e723`](design-dobby-pass-wave-followup-b9e723.md) | darn · solid | T5<br>T14<br>T39<br>T6<br>T15 |  |  | 3d<br>22h | dobby, batten |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (11)

[`test-cut`](design-test-cut.md) · Age 3d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Measure what the cut test suites no longer catch, with small faults put in on purpose**<br>• 60 small faults in the shed, webster and loom packages, run against the tests before and after each cut<br>• `beam: land_notice on` | [`test-cut-fault-study`](design-test-cut-fault-study.md) | darn · research | Drift-Baseline | neve |  | 6h<br>6h | testkit |

### Layer A (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **gitrepo: fold the local write, push, fetch and lock tests into their flows** | [`cut-gitrepo-writes-push`](design-cut-gitrepo-writes-push.md)<br>[Sketch](decision-cut-gitrepo-writes-push.md) | darn · light | T16 |  |  | 6h<br>6h | git |
| T20 | **fabriccore: trim the push, pull, Bolt, merge, removal, teardown and takeover tables** | [`cut-fabriccore-push-merge`](design-cut-fabriccore-push-merge.md)<br>[Sketch](decision-cut-fabriccore-push-merge.md) | darn · light | T19 |  |  | 6h<br>6h | fabric |
| T23 | **fabriccli: gather the hub tests in the add, push and sync flow and delete the rest** | [`cut-fabriccli-flows`](design-cut-fabriccli-flows.md)<br>[Sketch](decision-cut-fabriccli-flows.md) | darn · light | T22 |  |  | 6h<br>6h | fabric |
| T26 | **landingshed: trim the gate, fixer, batch, queue and parent lock tests** | [`cut-landing-gate-queue`](design-cut-landing-gate-queue.md)<br>[Sketch](decision-cut-landing-gate-queue.md) | darn · light | T25 |  |  | 6h<br>6h | landing |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **landingshed: trim the pull-request, description and config tests and move the notice's key choice** | [`cut-landing-pr-config`](design-cut-landing-pr-config.md)<br>[Sketch](decision-cut-landing-pr-config.md) | darn · light | T26 |  |  | 6h<br>6h | landing |

### Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | `draft` **gitrepo: remove the dead push code and fold the read, parity and tree stream tests** | [`cut-gitrepo-dead-push-reads`](design-cut-gitrepo-dead-push-reads.md)<br>[Sketch](decision-cut-gitrepo-dead-push-reads.md) | darn · light | T10 |  |  | 6h<br>6h | git |
| T19 | `draft` **fabriccore: one walk driver, the small tables trimmed and two unused fields gone** | [`cut-fabriccore-small-tables`](design-cut-fabriccore-small-tables.md)<br>[Sketch](decision-cut-fabriccore-small-tables.md) | darn · light | T10 |  |  | 6h<br>6h | fabric |
| T22 | `draft` **fabriccli: trim the tier0 tests to the guards the package owns** | [`cut-fabriccli-tier0`](design-cut-fabriccli-tier0.md)<br>[Sketch](decision-cut-fabriccli-tier0.md) | darn · light | T10 |  |  | 6h<br>6h | fabric |
| T24 | `draft` **pairteardown: extend the three tier2 flows, trim the tables over fakes and drop pairRemover** | [`cut-teardown-tests`](design-cut-teardown-tests.md)<br>[Sketch](decision-cut-teardown-tests.md) | darn · light | T10<br>T39 |  |  | 6h<br>6h | landing |
| T25 | `draft` **landingshed: real-gate steps in TestFinalize_OverRealHub, and the Finalize tests they replace** | [`cut-landing-finalize-flow`](design-cut-landing-finalize-flow.md)<br>[Sketch](decision-cut-landing-finalize-flow.md) | darn · light | T10<br>T1<br>T6 |  |  | 6h<br>6h | landing |

## [P0 Root: entries under no project](project-root.md) (18)

Owner `neve`

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Show the full hub name on the desktop shortcuts**<br>• A hub shortcut reads lym: loomyard in place of lym: ly | [`launcher-full-names`](design-launcher-full-names.md) | darn · light | Darn-Write | neve | `B [2]` | 2m<br>2m | desktop, dobby |
| T12 | **Run the pusher inside the dobby instead of one process per round window** | [`dobby-pass-wave-c21aa2-decisions`](design-dobby-pass-wave-c21aa2-decisions.md) | darn | Code-Burler-Fix | neve | `A [1]` | 3d<br>3d |  |
| T13 | **Show live agents and paused runs in their windows, and set the reminder switch of scribe**<br>• No terminal left on an empty shell, paused runs get their window back after a restart, and launched sessions silence the reminder of scribe | [`session-windows-and-env`](design-session-windows-and-env.md) | darn · light | Darn-Write | neve | `A [1]` | 23h<br>23h | reed, shuttle, tender, claude |
| T14 | **Name the Bolt checkout lock's holder** | [`heddle-launch-la-followup-a3d1c9`](design-heddle-launch-la-followup-a3d1c9.md) | darn · solid | Darn-Write | neve | `B [2]` | 3d<br>3d | fsutil, heddle |
| T21 | **Weaver refuses cards a plan amendment adds after its run began** | [`weaver-takes-added-cards`](design-weaver-takes-added-cards.md) | darn · solid | Darn-Write | neve | `A [1]` | 22h<br>2m | loom, webster |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Switch the language presets and hub configs to the new scribe skill names**<br>• Name <language>-code in place of <language>-comments, drop the -build skills, and cut the test-economy text to what only lym has | [`scribe-skill-switch`](design-scribe-skill-switch.md) | darn · light |  | 1 |  | 5h<br>5h | profiles, reconcile, stencil, docs |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T39 | **A beam's merge-in task reports an older merge commit as its landing and leaves the beam without the parent** | [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md) | darn · solid | T5 |  |  | 3d<br>3d | landing, dobby |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Farm faults fail gate runs as if the tree were wrong: cache damage, low space, build skew, unrun landing gate**<br>• Class farm-side faults as infrastructure faults, retried on the farm and never handed to a fixer | [`farm-faults-are-infra-faults`](design-farm-faults-are-infra-faults.md) | darn | T39 |  |  | 3d<br>3d | farm, gate, landing |
| T6 | **Close a beam whose pull request is merged without a merge-in, and finalize it on its own** | [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md) | darn · solid | T39 |  |  | 3d<br>3d | landing, dobby |

### Layer C (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land alone, and hold the landing lock through a farm outage**<br>• Close the two gaps landing-batch-keeps-place left that make waiting runs gate again | [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md) | darn | T39<br>T2 |  |  | 3d<br>3d | landing, gate, loom |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | T2 |  |  | 3d<br>3d | gate, loom, dotnet |
| T9 | **Gate peer start and the boot unit on an accepted hub** | [`machine-start-fa-followup-a9db22`](design-machine-start-fa-followup-a9db22.md) | darn · light | T2 |  |  | 3d<br>3d | farm |
| T15 | **Recover a stalled hosted pusher inside the dobby** | [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md) | darn · solid | T12<br>T5<br>T39<br>T6 |  |  | 3d<br>22h | dobby, fabric |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T2<br>T4<br>T21 |  |  | 3d<br>2m | gate, webster |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Operator step for dobby-pass-wave-c21aa2-decisions, asked in question #10610** | [`step-dobby-pass-wave-c2-73038ac1`](design-step-dobby-pass-wave-c2-73038ac1.md) |  | 3d<br>3d |  |

### Sketches (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| S1 |  | **Rewrite a whole repository to new writing and coding rules, from one lym command**<br>• A command files an interactive sampler task that agrees scope and models with the operator, pilots, then runs many workers | [`repo-rewrite`](design-repo-rewrite.md)<br>[Sketch](decision-repo-rewrite.md) |  | 23h<br>5h | loom, shuttle, lint, docs |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **The farm window on Windows is blank, and closing it can stop the farm**<br>• Show the farm state in the one window that holds WSL up, and say that closing it stops the farm | [`farm-window-says-nothing`](design-farm-window-says-nothing.md) |  | 0m<br>0m | farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>18h | codex, shuttle |
