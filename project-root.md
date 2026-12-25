# P0 Root: entries under no project

Rendered 2026-12-25 18:36 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Edit drops a trailing space of new_string: note it in the file-editing directive** | [`edit-trailing-space`](design-edit-trailing-space.md) | darn · light | landing · Finalize | neve | `A [1]` | 14m<br>11m | stencil |
| T7 | **Code-Burler-Fix gate halt reason does not name the failure that stopped it** | [`burler-fix-halt-no-cause`](design-burler-fix-halt-no-cause.md) | darn · light | landing · Finalize | neve | `A [1]` | 14m<br>11m | loom, burler |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Changed-stencils mail to the orch lists every stencil name and wastes context** | [`stencil-mail-lists-all-names`](design-stencil-mail-lists-all-names.md) | darn · light | T2<br>T7 |  |  | 13m<br>11m | loom, stencil |
| T9 | **Gate and farm faults: refusal text, sleep noise, file length, build mismatch, fixer edits, panic**<br>• The attempts spent on a no-peer refusal are fixed by 2952f3fa8. Left: a placement refusal names the tier alone, so a guard or vet step of a covered tier0 reads as tier0 itself needing a peer. | [`farm-refusal-hides-guard-step`](design-farm-refusal-hides-guard-step.md) | darn · solid | T4 |  |  | 14m<br>11m | gate, farm |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Weave stops: merge the parent for a missing cost baseline, and name the failed verify step** | [`weave-batch-gate-parent-merge`](design-weave-batch-gate-parent-merge.md) | darn · solid | T9 |  |  | 13m<br>11m | weaver, gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **Work a project towards a goal, driven by its beam's orch**<br>• One prompt states a goal; the orch runs rounds of tasks, and an independent agent judges whether it is reached | [`project-goal`](design-project-goal.md) | motif |  |  |  | 4m<br>0m | orch, workspaces, board |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2d<br>6h | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>2d | codex, shuttle |
