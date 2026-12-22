# Board

Rendered 2026-12-22 14:40 UTC; every age below is as of then.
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
| Re-login | `A [1]` 8d 5h left, until Dec 30 19:48 UTC; `B [2]` 5d 18h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (0)

[`peer-machines`](design-peer-machines.md) · Age 6d · Owner `neve`

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (2)

`unattended-nights` · Age 5d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 3d<br>2d | dobby, batten |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Driver liveness record kept fresh during a long tool call** | [`dobby-pass-wave-followup-b9e723`](design-dobby-pass-wave-followup-b9e723.md) | darn · solid | T11<br>T5<br>T14<br>T3<br>T39<br>T6<br>T15 |  |  | 2d<br>2d | dobby, batten |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (1)

[`test-cut`](design-test-cut.md) · Age 3d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md)<br>[Sketch](decision-test-cut-landing-fabric.md) | tapestry · light | halted · Weave · Weaver | neve | `B [2]` | 3d<br>2d | testkit |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Name the program, run and hub of a tenter budget alert, and send it only to that hub orch**<br>• Needs a tenter release whose events carry a label the caller sets per start | [`tenter-start-label-attribution`](design-tenter-start-label-attribution.md) | darn | halted · Finalize | neve | `B [2]` | 3d<br>2d | shuttle, dobby |

## [P0 Root: entries under no project](project-root.md) (22)

Owner `neve`

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Cut what waiting loom steps, the dobby, the pusher and gate card waits keep live**<br>• Profile and cut the 150-220 MiB the long-lived lym processes still hold after the loop fold | [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md) | darn | Darn-Write | neve | `B [2]` | 2d<br>2d | loom, dobby, gate |
| T7 | **decision rule takes a call for changed work when the run stands at Describe, which can change nothing** | [`decision-rule-at-describe`](design-decision-rule-at-describe.md) | darn | Darn-Write | neve | `A [1]` | 42m<br>19m | loom, orch |
| T10 | **Price the 5.6 models, and record the whole span of every session**<br>• Price rows for Opus 5.6 and Sonnet 5.6, and spans for webster and resumed sessions | [`session-prices-and-spans`](design-session-prices-and-spans.md) | darn | Darn-Write | neve | `A [1]` | 42m<br>19m | claude, shuttle, webster |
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
| T15 | **Recover a stalled hosted pusher inside the dobby** | [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md) | darn · solid | T12<br>T11<br>T5<br>T3<br>T39<br>T6 |  |  | 2d<br>2d | dobby, fabric |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T3<br>T2<br>T4 |  |  | 2d<br>2d | gate, webster |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | `draft` **Show live agents and paused runs in their windows, and set the reminder switch of scribe**<br>• No terminal left on an empty shell, paused runs get their window back after a restart, and launched sessions silence the reminder of scribe | [`session-windows-and-env`](design-session-windows-and-env.md) | darn |  |  |  | 42m<br>19m | reed, shuttle, tender, claude |

### Operator steps (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Operator step for dobby-pass-wave-c21aa2-decisions, asked in question #10610** | [`step-dobby-pass-wave-c2-73038ac1`](design-step-dobby-pass-wave-c2-73038ac1.md) |  | 2d<br>2d |  |
| U2 |  | **Operator step for session-prices-and-spans, asked in question #10801** | [`step-session-prices-and-dcfed26c`](design-step-session-prices-and-dcfed26c.md) |  | 3m<br>3m |  |

### Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 2w<br>7d | codex, shuttle |
| E2 |  | **Remove all tenting from Loomyard, after tagging the code**<br>• Loomyard drops tenter, its policies, the git shim and the strand broker while the new tenter is built; needs the farm | [`tenting-removal`](design-tenting-removal.md) |  |  | 9m<br>9m | shuttle, gate, git, cli, docs |
| E3 |  | **Lint comments that describe other parts of the system, and cut the existing ones**<br>• lint-comments flags long blocks and lines naming another package; a program picks the existing comments to cut, one package first | [`comment-cleanup`](design-comment-cleanup.md) | E2 |  | 9m<br>9m | lint, docs |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | `parked` **Faster forwarded commits and reads through the git shim**<br>• **Parked**: Operator parked it: the shim's cost is a few seconds per run, not a priority now<br>• Cut the tenter start per forwarded git write, and the lym binary start per read call | [`gitshim-commit-speed`](design-gitshim-commit-speed.md) |  |  | 2d<br>2d | git, shuttle |
| F2 |  | **Lym commits for an agent in a tent, asked through a mailbox of files**<br>• The agent writes a request file in a listed directory; lym checks it, commits outside the tent and writes the answer back | [`tent-commit-mailbox`](design-tent-commit-mailbox.md) | `ten:F1` |  | 0m<br>0m | shuttle, git, cli |
