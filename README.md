# Board

Rendered 2026-12-22 17:11 UTC; every age below is as of then.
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
| Re-login | `A [1]` 8d 2h left, until Dec 30 19:48 UTC; `B [2]` 5d 16h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 7d · Owner `neve`

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Peer to peer gate runs with one opt-in per machine, over Tailscale or SSH on the LAN**<br>• Opted-in machines find each other and exchange gate runs by role, with no approval per pair | [`peer-one-opt-in`](design-peer-one-opt-in.md) |  | 47m<br>47m | farm, gate |

## [P2 Remove tenter from Loomyard](project-tenter-out-of-loomyard.md) (3)

[`tenter-out-of-loomyard`](design-tenter-out-of-loomyard.md) · Age 1h · Owner `neve`

Loomyard drops all tenting while the new tenter is built on its own in the hub ten

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Remove the git shim, the strand broker and the requests a tented session sends to the host**<br>• `beam: gate_host local` | [`tent-out-1-exits`](design-tent-out-1-exits.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | shuttle, git, cli, docs |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Remove the tent around LLM sessions and retire shuttle.tenting**<br>• `beam: gate_host local` | [`tent-out-4-sessions`](design-tent-out-4-sessions.md) | darn · solid | T11 |  |  | 1h<br>1h | shuttle, cli, docs |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Remove internal/tenting, lym tenter, the host git policy and every check of being inside a tent**<br>• `beam: gate_host local` | [`tent-out-5-rest`](design-tent-out-5-rest.md) | darn · solid | T11<br>T20<br>T7 |  |  | 1h<br>0m | shuttle, git, cli, docs |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (2)

`unattended-nights` · Age 5d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 3d<br>3d | dobby, batten |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Driver liveness record kept fresh during a long tool call** | [`dobby-pass-wave-followup-b9e723`](design-dobby-pass-wave-followup-b9e723.md) | darn · solid | T5<br>T14<br>T3<br>T39<br>T6<br>T15 |  |  | 2d<br>1h | dobby, batten |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (3)

[`test-cut`](design-test-cut.md) · Age 3d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Bench the gate time of the landing, fabric and git packages before and after their test cut**<br>• Run time of the packages test-cut-landing-fabric touched, before and after it landed, on Neve.<br>• `beam: gate_host local` | [`landing-fabric-gate-bench`](design-landing-fabric-gate-bench.md) | darn · research | Darn-Write | neve | `B [2]` | 6m<br>6m | testkit |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Revert the landing, fabric and git test cut**<br>• Takes commit 77ef2fb2f back out of main, before the work is redone.<br>• `beam: gate_host local` | [`revert-landing-fabric-cut`](design-revert-landing-fabric-cut.md) | darn · light |  | 1 |  | 0m<br>0m | testkit, landing, fabric, git |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | `draft` **Design a proper test cut of the landing, fabric and git packages**<br>• Redoes the reverted test-cut-landing-fabric; the operator reviews the Sketch before anything is built.<br>• `beam: gate_host local` | [`landing-fabric-cut-redo`](design-landing-fabric-cut-redo.md) | motif · solid | T7 |  |  | 0m<br>0m | testkit, landing, fabric, git |

## [P0 Root: entries under no project](project-root.md) (19)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Cut what waiting loom steps, the dobby, the pusher and gate card waits keep live**<br>• Profile and cut the 150-220 MiB the long-lived lym processes still hold after the loop fold | [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md) | darn | Darn-Write | neve | `B [2]` | 2d<br>2d | loom, dobby, gate |
| T12 | **Run the pusher inside the dobby instead of one process per round window** | [`dobby-pass-wave-c21aa2-decisions`](design-dobby-pass-wave-c21aa2-decisions.md) | darn | Code-Burler-Fix | neve | `A [1]` | 2d<br>2d |  |
| T14 | **Name the Bolt checkout lock's holder** | [`heddle-launch-la-followup-a3d1c9`](design-heddle-launch-la-followup-a3d1c9.md) | darn · solid | Darn-Write | neve | `B [2]` | 2d<br>2d | fsutil, heddle |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **loom remove-card leaves ranged, listed and table-cell card numbers wrong** | [`remove-card-ranged-references`](design-remove-card-ranged-references.md) | darn · light | T3 |  |  | 2d<br>2d | loom, parsers |
| T39 | **A beam's merge-in task reports an older merge commit as its landing and leaves the beam without the parent** | [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md) | darn · solid | T5<br>T3 |  |  | 2d<br>2d | landing, dobby |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Farm faults fail gate runs as if the tree were wrong: cache damage, low space, build skew, unrun landing gate**<br>• Class farm-side faults as infrastructure faults, retried on the farm and never handed to a fixer | [`farm-faults-are-infra-faults`](design-farm-faults-are-infra-faults.md) | darn | T3<br>T39 |  |  | 2d<br>2d | farm, gate, landing |
| T6 | **Close a beam whose pull request is merged without a merge-in, and finalize it on its own** | [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md) | darn · solid | T39 |  |  | 2d<br>2d | landing, dobby |

### Layer C (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land alone, and hold the landing lock through a farm outage**<br>• Close the two gaps landing-batch-keeps-place left that make waiting runs gate again | [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md) | darn | T3<br>T39<br>T2 |  |  | 2d<br>2d | landing, gate, loom |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | T3<br>T2 |  |  | 2d<br>2d | gate, loom, dotnet |
| T9 | **Gate peer start and the boot unit on an accepted hub** | [`machine-start-fa-followup-a9db22`](design-machine-start-fa-followup-a9db22.md) | darn · light | T2 |  |  | 2d<br>2d | farm |
| T15 | **Recover a stalled hosted pusher inside the dobby** | [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md) | darn · solid | T12<br>T5<br>T3<br>T39<br>T6 |  |  | 2d<br>1h | dobby, fabric |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T3<br>T2<br>T4 |  |  | 2d<br>2d | gate, webster |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | `draft` **Show live agents and paused runs in their windows, and set the reminder switch of scribe**<br>• No terminal left on an empty shell, paused runs get their window back after a restart, and launched sessions silence the reminder of scribe | [`session-windows-and-env`](design-session-windows-and-env.md) | darn |  |  |  | 3h<br>2h | reed, shuttle, tender, claude |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Operator step for dobby-pass-wave-c21aa2-decisions, asked in question #10610** | [`step-dobby-pass-wave-c2-73038ac1`](design-step-dobby-pass-wave-c2-73038ac1.md) |  | 2d<br>2d |  |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Weaver refuses cards a plan amendment adds after its run began** | [`weaver-takes-added-cards`](design-weaver-takes-added-cards.md) |  | 1h<br>1h | loom, webster |

### Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 2w<br>19m | codex, shuttle |
| E2 |  | **Remove lymtemp.SessionDir or give it a caller**<br>• no main reaches lymtemp.SessionDir since the tent removals | [`lymtemp-sessiondir-unused`](design-lymtemp-sessiondir-unused.md) |  |  | 18m<br>18m | cwd |
| E3 |  | **Lint comments that describe other parts of the system, and cut the existing ones**<br>• lint-comments flags long blocks and lines naming another package; a program picks the existing comments to cut, one package first | [`comment-cleanup`](design-comment-cleanup.md) | T21 |  | 2h<br>19m | lint, docs |
| E4 |  | **Remove lymtemp.writeSessionOwner with SessionDir or give it a caller**<br>• no main reaches lymtemp.writeSessionOwner; its one caller is the unused SessionDir | [`lymtemp-writeowner-unused`](design-lymtemp-writeowner-unused.md) |  |  | 18m<br>18m | cwd |
