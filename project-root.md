# P0 Root: entries under no project

Rendered 2026-12-25 19:27 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Gate and farm faults: refusal text, sleep noise, file length, build mismatch, fixer edits, panic**<br>• The attempts spent on a no-peer refusal are fixed by 2952f3fa8. Left: a placement refusal names the tier alone, so a guard or vet step of a covered tier0 reads as tier0 itself needing a peer. | [`farm-refusal-hides-guard-step`](design-farm-refusal-hides-guard-step.md) | darn · solid | landing · Finalize | neve | `A [1]` | 1h<br>1h | gate, farm |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Weave stops: merge the parent for a missing cost baseline, and name the failed verify step** | [`weave-batch-gate-parent-merge`](design-weave-batch-gate-parent-merge.md) | darn · solid | T9 |  |  | 1h<br>1h | weaver, gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **Give a note from a run the project of its task**<br>• A finding a run files with no project goes into the project of its task, not the root | [`run-note-default-project`](design-run-note-default-project.md) | darn · light |  |  |  | 12m<br>12m | board |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2d<br>7h | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>2d | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **Decide what to fix after the five C# runs**<br>• No report reads a run of a hub anchored in a subdirectory, and a gate call over two .NET test projects fails | [`csharp-run-trial-decisions`](design-csharp-run-trial-decisions.md) |  | 41m<br>41m | dotnet, report, gate |
