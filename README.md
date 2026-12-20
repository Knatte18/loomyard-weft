# Board

Rendered 2026-12-20 10:33 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **14** | **A** | **auto** | `14` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm** |
| Intake | every `60` min, triage wait `1` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 10d 9h left, until Dec 30 19:48 UTC; `B [2]` 7d 23h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (0)

[`peer-machines`](design-peer-machines.md) · Age 4d · Owner `neve`

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (2)

`unattended-nights` · Age 3d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 21h<br>19h | dobby, batten |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Driver liveness record kept fresh during a long tool call** | [`dobby-pass-wave-followup-b9e723`](design-dobby-pass-wave-followup-b9e723.md) | darn · solid |  |  |  | 1m<br>0m | dobby, batten |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (1)

[`test-cut`](design-test-cut.md) · Age 20h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md)<br>[Sketch](decision-test-cut-landing-fabric.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 20h<br>19h | testkit |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Name the program, run and hub of a tenter budget alert, and send it only to that hub orch**<br>• Needs a tenter release whose events carry a label the caller sets per start | [`tenter-start-label-attribution`](design-tenter-start-label-attribution.md) | darn | Code-Burler-Fix | neve | `B [2]` | 23h<br>45m | shuttle, dobby |

## [P0 Root: entries under no project](project-root.md) (18)

Owner `neve`

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **PrimeOfHub takes a foreign clone in the hub directory for the prime** | [`prime-of-hub-picks-foreign-clone`](design-prime-of-hub-picks-foreign-clone.md) | darn | landing · Finalize | neve | `B [2]` | 51m<br>51m | fabric |
| T10 | **Session launches without heddle file entries when the Bolt checkout stays locked for 30s** | [`heddle-launch-lacks-file-entries`](design-heddle-launch-lacks-file-entries.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | heddle, shuttle |
| T12 | **Run the pusher inside the dobby instead of one process per round window** | [`dobby-pass-wave-c21aa2-decisions`](design-dobby-pass-wave-c21aa2-decisions.md) | darn | Code-Burler-Review | neve | `A [1]` | 13h<br>1h |  |
| T13 | **Machine start runs the farm server and its swap probe on a machine that serves no farm** | [`machine-start-farm-on-non-farm`](design-machine-start-farm-on-non-farm.md) | darn | landing · Finalize | neve | `B [2]` | 51m<br>51m | farm |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | landing · Finalize | neve | `B [2]` | 19h<br>13h | gate, farm |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Cut what waiting loom steps, the dobby, the pusher and gate card waits keep live**<br>• Profile and cut the 150-220 MiB the long-lived lym processes still hold after the loop fold | [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md) | darn | T21 |  |  | 14h<br>13h | loom, dobby, gate |
| T14 | **Name the Bolt checkout lock's holder** | [`heddle-launch-la-followup-a3d1c9`](design-heddle-launch-la-followup-a3d1c9.md) | darn · solid | T10 |  |  | 6m<br>5m | fsutil, heddle |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **loom remove-card leaves ranged, listed and table-cell card numbers wrong** | [`remove-card-ranged-references`](design-remove-card-ranged-references.md) | darn · light | T3 |  |  | 3h<br>24m | loom, parsers |
| T39 | **A beam's merge-in task reports an older merge commit as its landing and leaves the beam without the parent** | [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md) | darn · solid | T5<br>T3 |  |  | 13h<br>13h | landing, dobby |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Farm faults fail gate runs as if the tree were wrong: cache damage, low space, build skew, unrun landing gate**<br>• Class farm-side faults as infrastructure faults, retried on the farm and never handed to a fixer | [`farm-faults-are-infra-faults`](design-farm-faults-are-infra-faults.md) | darn | T21<br>T3<br>T13<br>T39 |  |  | 3h<br>24m | farm, gate, landing |
| T6 | **Close a beam whose pull request is merged without a merge-in, and finalize it on its own** | [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md) | darn · solid | T39 |  |  | 1h<br>24m | landing, dobby |

### Layer D (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land alone, and hold the landing lock through a farm outage**<br>• Close the two gaps landing-batch-keeps-place left that make waiting runs gate again | [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md) | darn | T3<br>T39<br>T2 |  |  | 1h<br>24m | landing, gate, loom |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | T21<br>T3<br>T2 |  |  | 13h<br>24m | gate, loom, dotnet |
| T9 | **Gate peer start and the boot unit on an accepted hub** | [`machine-start-fa-followup-a9db22`](design-machine-start-fa-followup-a9db22.md) | darn · light | T21<br>T13<br>T2 |  |  | 8m<br>8m | farm |
| T15 | **Recover a stalled hosted pusher inside the dobby** | [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md) | darn · solid | T12<br>T11<br>T5<br>T3<br>T39<br>T6<br>T7 |  |  | 3m<br>2m | dobby, fabric |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T21<br>T3<br>T2<br>T4 |  |  | 29m<br>23m | gate, webster |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: WSL autoMemoryReclaim at the 32 GB cap**<br>• Keep memory=32GB and add autoMemoryReclaim=gradual in .wslconfig | [`septim-wsl-memory-48gb`](design-septim-wsl-memory-48gb.md) |  | 13h<br>0m |  |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>5d | codex, shuttle |
