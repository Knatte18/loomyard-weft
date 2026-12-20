# Board

Rendered 2026-12-20 10:05 UTC; every age below is as of then.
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
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 10d 9h left, until Dec 30 19:48 UTC; `B [2]` 7d 23h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (0)

[`peer-machines`](design-peer-machines.md) · Age 4d · Owner `neve`

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (1)

`unattended-nights` · Age 3d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | Darn-Write | neve | `A [1]` | 21h<br>19h | dobby, batten |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (1)

[`test-cut`](design-test-cut.md) · Age 19h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md)<br>[Sketch](decision-test-cut-landing-fabric.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 19h<br>18h | testkit |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Name the program, run and hub of a tenter budget alert, and send it only to that hub orch**<br>• Needs a tenter release whose events carry a label the caller sets per start | [`tenter-start-label-attribution`](design-tenter-start-label-attribution.md) | darn | Darn-Write | neve | `A [1]` | 23h<br>17m | shuttle, dobby |

## [P0 Root: entries under no project](project-root.md) (24)

Owner `neve`

### Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **PrimeOfHub takes a foreign clone in the hub directory for the prime** | [`prime-of-hub-picks-foreign-clone`](design-prime-of-hub-picks-foreign-clone.md) | darn | Code-Burler-Fix | neve | `A [1]` | 24m<br>24m | fabric |
| T10 | **Session launches without heddle file entries when the Bolt checkout stays locked for 30s** | [`heddle-launch-lacks-file-entries`](design-heddle-launch-lacks-file-entries.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 1h<br>59m | heddle, shuttle |
| T12 | **Run the pusher inside the dobby instead of one process per round window** | [`dobby-pass-wave-c21aa2-decisions`](design-dobby-pass-wave-c21aa2-decisions.md) | darn | Code-Burler-Fix | neve | `B [2]` | 13h<br>57m |  |
| T13 | **Machine start runs the farm server and its swap probe on a machine that serves no farm** | [`machine-start-farm-on-non-farm`](design-machine-start-farm-on-non-farm.md) | darn | Code-Burler-Review | neve | `A [1]` | 24m<br>24m | farm |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 19h<br>13h | gate, farm |
| T38 | **Size the farm RAM root from the machine memory instead of a fixed 16 GB**<br>• The 16 GB RAM root caps the farm while septim has 64 GB; size it from memory with a per-machine override<br>• `beam: land_notice on` | [`farm-ram-root-from-memory`](design-farm-ram-root-from-memory.md) | darn | Code-Burler-Fix | neve | `B [2]` | 13h<br>13h | farm |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Cut what waiting loom steps, the dobby, the pusher and gate card waits keep live**<br>• Profile and cut the 150-220 MiB the long-lived lym processes still hold after the loop fold | [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md) | darn | T21 |  |  | 13h<br>13h | loom, dobby, gate |

### Layer B (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **loom remove-card leaves ranged and mixed-list card references wrong** | [`remove-card-ranged-references`](design-remove-card-ranged-references.md) | darn · light | T3 |  |  | 2h<br>2h | loom, parsers |
| T39 | **A beam's merge-in task reports an older merge commit as its landing and leaves the beam without the parent** | [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md) | darn · solid | T5<br>T3 |  |  | 13h<br>13h | landing, dobby |
| T41 | **lym gate test --tier 3 hides passing tests' output rows and refuses targets without a hint** | [`gate-test-output-hint`](design-gate-test-output-hint.md) | darn · light | T21<br>T3 |  |  | 13h<br>13h | gate, dotnet |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Finalize escalates a landing gate that never ran as a missing decision** | [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md) | darn · solid | T21<br>T3<br>T38<br>T39<br>T41 |  |  | 2h<br>2h | landing, gate, farm |

### Layer D (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land ahead of waiting runs** | [`landing-batch-ke-followup-377eee`](design-landing-batch-ke-followup-377eee.md) | darn · solid | T3<br>T39<br>T14<br>T22 |  |  | 1h<br>1h | landing, loom |
| T2 | **A farm tier2 run fails vet on a truncated cgo file of an untouched dependency**<br>• Farm vet read an empty _cgo_import.go for tree-sitter-typescript and started no test binary | [`farm-vet-truncated-cgo-file`](design-farm-vet-truncated-cgo-file.md) | darn · solid | T38<br>T14 |  |  | 2h<br>58m | farm, gate |
| T18 | **gate cost budget finding does not say what the baseline was measured on** | [`cost-finding-baseline-provenance`](design-cost-finding-baseline-provenance.md) | darn · light | T21<br>T3<br>T41<br>T14 |  |  | 2h<br>2h | gate |

### Layer E (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Hold the landing lock through a farm outage instead of halting the batch leader** | [`landing-lock-held-through-outage`](design-landing-lock-held-through-outage.md) | darn · solid | T14<br>T1 |  |  | 27m<br>26m | landing, gate |
| T6 | **lym beam ready asks for a merge-in after the beam's own pull request is squash-merged** | [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md) | darn · solid | T39<br>T14<br>T1 |  |  | 1h<br>59m | landing |
| T9 | **Farm build skew refuses a gate run after the slot wait, and its way forward omits --host local** | [`farm-skew-refusal-way-forward`](design-farm-skew-refusal-way-forward.md) | darn · solid | T21<br>T3<br>T38<br>T41<br>T14<br>T18<br>T2 |  |  | 1h<br>58m | farm, gate |

### Layer F (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T21<br>T3<br>T41<br>T14<br>T18<br>T2<br>T9<br>T4 |  |  | 2m<br>0m | gate, webster |
| T19 | **Finalize a beam once its recorded pull request is merged** | [`beam-ready-auto-finalize`](design-beam-ready-auto-finalize.md) | darn | T6 |  |  | 1h<br>57m | landing, dobby |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **validate-plan falls back to the import-path scan when no gate slot frees within a minute** | [`validate-plan-slot-wait-fallback`](design-validate-plan-slot-wait-fallback.md) | darn · light | T21<br>T3<br>T41<br>T14<br>T18<br>T2<br>T9<br>T4<br>T22<br>T1<br>T8 |  |  | 2m<br>0m | loom, quarry, gate |

### Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **remove-card leaves stale card numbers in ranges and table cells** | [`remove-card-table-cell-numbers`](design-remove-card-table-cell-numbers.md) | darn · light | T3<br>T22<br>T1<br>T15 |  |  | 2m<br>0m | loom, parsers |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | `draft` **Farm machine faults fail or repeat gate runs: bad build-cache entry and low free space** | [`farm-bad-build-cache-entry`](design-farm-bad-build-cache-entry.md) | darn · solid | T21<br>T3<br>T41<br>T14<br>T18<br>T2<br>T9<br>T4<br>T38<br>T13<br>T8<br>T15 |  |  | 2m<br>0m | farm, gate |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: let WSL use 48 GB** | [`septim-wsl-memory-48gb`](design-septim-wsl-memory-48gb.md) |  | 13h<br>13h |  |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>5d | codex, shuttle |
