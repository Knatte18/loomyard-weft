# P0 Root: entries under no project

Rendered 2026-12-20 07:10 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Farm gate calls are refused while a landing's release is on its way to the farm**<br>• `beam: land_notice on` | [`farm-refuses-during-deploy-gap`](design-farm-refuses-during-deploy-gap.md) | darn · solid | Darn-Write | neve | `A [1]` | 10h<br>10h | gate, farm, deploy |
| T2 | **A landing notice waits for the batched dobby report instead of reaching the orch at once**<br>• testtiming-redundancy-memory landed at 19:06 on 2026-12-19; its notice reached the orch only in a batched dobby report about 40 minutes later | [`land-notice-missing-on-landing`](design-land-notice-missing-on-landing.md) | darn · light | landing · Finalize | neve | `A [1]` | 12h<br>10h | dobby, creel |
| T6 | **Cost gate halts a run on baselines set by landings the branch lacks** | [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 12h<br>10h | gate, loom |
| T20 | **Measure a cold restore sent bytes per language from lym, with no operator step**<br>• Build a measurement of a cold restore sent bytes inside a tent of its own, run it per language and propose session_bytes | [`cold-restore-bytes-in-lym`](design-cold-restore-bytes-in-lym.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 14h<br>11h | shuttle, gate |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Landing batch keeps its place when its gate fails without a test failure**<br>• A batch landing gate that fails on a farm refusal drops every queued run, and each then rebases and reruns a full landing gate on this machine<br>• `beam: land_notice on` | [`landing-batch-keeps-place`](design-landing-batch-keeps-place.md) | darn · solid |  | 1 |  | 9h<br>3m | loom, gate, landing |
| T40 | **Preflight worktree-clean blocks a run on lym's own untracked .lym/ directory** | [`preflight-untracked-dot-lym`](design-preflight-untracked-dot-lym.md) | darn · light |  | 14 |  | 10h<br>10h | preflight, fabric |

## Layer A (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **loop-exited names an already finished step as in flight** | [`loop-exited-names-finished-step`](design-loop-exited-names-finished-step.md) | darn · light | T20 |  |  | 3m<br>0m | shed, shuttle |
| T13 | **A beam bring-up acts on the prime orch strand name when its own strand is unlisted** | [`beam-orch-strand-unlisted-name`](design-beam-orch-strand-unlisted-name.md) | darn · light | T19 |  |  | 10h<br>10h | orch, creel |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | T10<br>T1 |  |  | 16h<br>10h | gate, farm |
| T38 | **Size the farm RAM root from the machine memory instead of a fixed 16 GB**<br>• The 16 GB RAM root caps the farm while septim has 64 GB; size it from memory with a per-machine override<br>• `beam: land_notice on` | [`farm-ram-root-from-memory`](design-farm-ram-root-from-memory.md) | darn | T19 |  |  | 10h<br>10h | farm |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Cut what waiting loom steps, the dobby, the pusher and gate card waits keep live**<br>• Profile and cut the 150-220 MiB the long-lived lym processes still hold after the loop fold | [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md) | darn | T12<br>T10<br>T17<br>T29<br>T2<br>T21<br>T6 |  |  | 10h<br>10h | loom, dobby, gate |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T39 | **A beam's merge-in task reports an older merge commit as its landing and leaves the beam without the parent** | [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md) | darn · solid | T5<br>T2<br>T3 |  |  | 10h<br>10h | landing, dobby |
| T41 | **lym gate test --tier 3 hides passing tests' output rows and refuses targets without a hint** | [`gate-test-output-hint`](design-gate-test-output-hint.md) | darn · light | T21<br>T6<br>T20<br>T1<br>T3 |  |  | 10h<br>10h | gate, dotnet |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Finalize escalates a landing gate that never ran as a missing decision** | [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md) | darn · solid | T21<br>T6<br>T20<br>T1<br>T3<br>T38<br>T39<br>T41<br>T11<br>T34 |  |  | 2m<br>0m | landing, gate, farm |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **gate cost budget finding does not say what the baseline was measured on** | [`cost-finding-baseline-provenance`](design-cost-finding-baseline-provenance.md) | darn · light | T21<br>T6<br>T20<br>T1<br>T3<br>T41<br>T11<br>T14 |  |  | 2m<br>0m | gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | `draft` **loom remove-card leaves ranged and mixed-list card references wrong** | [`remove-card-ranged-references`](design-remove-card-ranged-references.md) | darn · light | T6<br>T3<br>T11 |  |  | 2m<br>0m | loom, parsers |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: let WSL use 48 GB** | [`septim-wsl-memory-48gb`](design-septim-wsl-memory-48gb.md) |  | 10h<br>10h |  |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide on the dobby CPU and pusher starts after in-process passes** | [`dobby-pass-wave-c21aa2-decisions`](design-dobby-pass-wave-c21aa2-decisions.md) |  | 10h<br>10h |  |
