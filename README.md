# Board

Rendered 2026-12-25 18:24 UTC; every age below is as of then.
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
| Re-login | `A [1]` 5d 1h left, until Dec 30 19:48 UTC; `B [2]` 2d 15h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (2)

[`peer-machines`](design-peer-machines.md) · Age 10d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Find a Windows farm machine by name on the local network**<br>• A machine that runs lym in WSL neither announces itself nor hears others, so a join there needs an address | [`wsl-lan-announce`](design-wsl-lan-announce.md) | darn · solid | Darn-Write | neve | `A [1]` | 1d<br>3m | farm |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U3 |  | **Join a laptop outside the tailnet to the farm through Neve**<br>• The relay is deployed and never tried on real machines | [`laptop-join-through-neve`](design-laptop-join-through-neve.md) |  | 33m<br>33m | farm |

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (4)

[`unattended-nights`](design-unattended-nights.md) · Age 8d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

### Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **An intake start cut off midway leaves an idle agent nobody notices**<br>• The session opens before its task is sent, so a killed start leaves it live with nothing to do | [`intake-start-cut-off`](design-intake-start-cut-off.md) | darn · solid |  |  |  | 2m<br>1m | board, shuttle, dobby |
| T3 | `draft` **Break runs on purpose in lyt and see what recovers by itself**<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver | U1 |  |  | 33m<br>33m | dobby, farm |
| T5 | `draft` **Measure three and six whole gates at once on Septim**<br>• Whether six run slots hold at 32 threads and 32 GB, and whether more are worth trying | [`septim-six-gates`](design-septim-six-gates.md) | darn · research | U1 |  |  | 33m<br>33m | farm, gate |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script and gaming mode into use**<br>• A deploy, one run of the new Windows script, the list of games, and the Process Lasso rule removed | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 2m<br>2m | farm |

## [P5 A run in a C# repository goes from start to landing without help](project-csharp-runs.md) (1)

[`csharp-runs`](design-csharp-runs.md) · Age 33m · Owner `neve`

Real tasks in the sandbox hub cs, then a fix for each fault they show

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Run five real C# tasks in cs from start to landing**<br>• Lists what stops or slows a run in a C# repository, each fault with its place in the code | [`csharp-run-trial`](design-csharp-run-trial.md) | darn · driver | Darn-Write | neve | `A [1]` | 33m<br>3m | dotnet |

## [P6 Make the hub view a page the operator uses daily](project-hub-view-daily-use.md) (1)

[`hub-view-daily-use`](design-hub-view-daily-use.md) · Age 33m · Owner `neve`

The operator clicks through it once; the orch turns the list into a few tasks

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Click through the hub view and say what is wrong or missing**<br>• The orch opens it and writes the tasks from what the operator says | [`hub-view-walkthrough`](design-hub-view-walkthrough.md) |  | 33m<br>33m | report |

## [P0 Root: entries under no project](project-root.md) (13)

Owner `neve`

### Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Edit drops a trailing space of new_string: note it in the file-editing directive** | [`edit-trailing-space`](design-edit-trailing-space.md) | darn · light |  |  |  | 2m<br>0m | stencil |
| T7 | `draft` **Code-Burler-Fix gate halt reason does not name the failure that stopped it** | [`burler-fix-halt-no-cause`](design-burler-fix-halt-no-cause.md) | darn · light |  |  |  | 2m<br>0m | loom, burler |
| T8 | `draft` **Changed-stencils mail to the orch lists every stencil name and wastes context** | [`stencil-mail-lists-all-names`](design-stencil-mail-lists-all-names.md) | darn · light |  |  |  | 2m<br>0m | loom, stencil |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2d<br>6h | farm |

### Bugs (7)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Card gate passes a production file over the file-length cap** | [`card-gate-skips-file-length`](design-card-gate-skips-file-length.md) |  | 1m<br>1m | gate |
| B3 |  | **Farm placement refusal names tier0, not its guard or vet step**<br>• The attempts spent on a no-peer refusal are fixed by 2952f3fa8. Left: a placement refusal names the tier alone, so a guard or vet step of a covered tier0 reads as tier0 itself needing a peer. | [`farm-refusal-hides-guard-step`](design-farm-refusal-hides-guard-step.md) |  | 2m<br>2m | gate, farm |
| B4 |  | **Gate fails a package on sampled sleep seconds that vary run to run on the same tree** | [`sleep-seconds-noise-fails-gate`](design-sleep-seconds-noise-fails-gate.md) |  | 2m<br>2m | gate |
| B5 |  | **Weave plan-level verify stop names no failing test and no other cause** | [`weave-verify-stop-no-cause`](design-weave-verify-stop-no-cause.md) |  | 1m<br>1m | weaver |
| B6 |  | **Farm build mismatch or listener drain fails the gate instead of falling back to another host** | [`farm-build-mismatch-fails-gate`](design-farm-build-mismatch-fails-gate.md) |  | 1m<br>1m | farm, gate |
| B7 |  | **Gate report does not list the files a cold fixer changed**<br>• The cold fixer started on a farm refusal is fixed by 2952f3fa8. Left: the report names only fixer edits that conflict with card work, so other edits show only in the fixer reply, which can say nothing changed. | [`cold-fixer-edits-unreported`](design-cold-fixer-edits-unreported.md) |  | 1m<br>1m | gate |
| B8 |  | **Farm gate reports a Go compiler panic on a peer as a failure of the change** | [`farm-compiler-panic-fails-gate`](design-farm-compiler-panic-fails-gate.md) |  | 1m<br>1m | farm, gate |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1d | codex, shuttle |
| E4 |  | **Weave halts for a manual parent merge when the branch lacks a cost baseline's commit** | [`weave-batch-gate-parent-merge`](design-weave-batch-gate-parent-merge.md) |  | 2m<br>2m | weaver, gate |
