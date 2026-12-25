# P0 Root: entries under no project

Rendered 2026-12-25 18:24 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Edit drops a trailing space of new_string: note it in the file-editing directive** | [`edit-trailing-space`](design-edit-trailing-space.md) | darn · light |  |  |  | 2m<br>0m | stencil |
| T7 | `draft` **Code-Burler-Fix gate halt reason does not name the failure that stopped it** | [`burler-fix-halt-no-cause`](design-burler-fix-halt-no-cause.md) | darn · light |  |  |  | 2m<br>0m | loom, burler |
| T8 | `draft` **Changed-stencils mail to the orch lists every stencil name and wastes context** | [`stencil-mail-lists-all-names`](design-stencil-mail-lists-all-names.md) | darn · light |  |  |  | 2m<br>0m | loom, stencil |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2d<br>6h | farm |

## Bugs (7)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Card gate passes a production file over the file-length cap** | [`card-gate-skips-file-length`](design-card-gate-skips-file-length.md) |  | 1m<br>1m | gate |
| B3 |  | **Farm placement refusal names tier0, not its guard or vet step**<br>• The attempts spent on a no-peer refusal are fixed by 2952f3fa8. Left: a placement refusal names the tier alone, so a guard or vet step of a covered tier0 reads as tier0 itself needing a peer. | [`farm-refusal-hides-guard-step`](design-farm-refusal-hides-guard-step.md) |  | 2m<br>2m | gate, farm |
| B4 |  | **Gate fails a package on sampled sleep seconds that vary run to run on the same tree** | [`sleep-seconds-noise-fails-gate`](design-sleep-seconds-noise-fails-gate.md) |  | 2m<br>2m | gate |
| B5 |  | **Weave plan-level verify stop names no failing test and no other cause** | [`weave-verify-stop-no-cause`](design-weave-verify-stop-no-cause.md) |  | 1m<br>1m | weaver |
| B6 |  | **Farm build mismatch or listener drain fails the gate instead of falling back to another host** | [`farm-build-mismatch-fails-gate`](design-farm-build-mismatch-fails-gate.md) |  | 1m<br>1m | farm, gate |
| B7 |  | **Gate report does not list the files a cold fixer changed**<br>• The cold fixer started on a farm refusal is fixed by 2952f3fa8. Left: the report names only fixer edits that conflict with card work, so other edits show only in the fixer reply, which can say nothing changed. | [`cold-fixer-edits-unreported`](design-cold-fixer-edits-unreported.md) |  | 1m<br>1m | gate |
| B8 |  | **Farm gate reports a Go compiler panic on a peer as a failure of the change** | [`farm-compiler-panic-fails-gate`](design-farm-compiler-panic-fails-gate.md) |  | 1m<br>1m | farm, gate |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1d | codex, shuttle |
| E4 |  | **Weave halts for a manual parent merge when the branch lacks a cost baseline's commit** | [`weave-batch-gate-parent-merge`](design-weave-batch-gate-parent-merge.md) |  | 2m<br>2m | weaver, gate |
