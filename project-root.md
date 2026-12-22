# P0 Root: entries under no project

Rendered 2026-12-22 14:11 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **halts** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Cut what waiting loom steps, the dobby, the pusher and gate card waits keep live**<br>• Profile and cut the 150-220 MiB the long-lived lym processes still hold after the loop fold | [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md) | darn | Darn-Write | neve | `B [2]` | 2d<br>2d | loom, dobby, gate |
| T10 | **Bench Opus 5.6 and Sonnet 5.6 against 5.5 on speed, quality and fan-out**<br>• Review replays with and without a lens fan and one coding task, on account B, with no heavy gates<br>• `beam: land_notice on` | [`model-bench-5-6`](design-model-bench-5-6.md) | darn · research | landing · Finalize | neve | `B [2]` | 53m<br>53m | claude |
| T12 | **Run the pusher inside the dobby instead of one process per round window** | [`dobby-pass-wave-c21aa2-decisions`](design-dobby-pass-wave-c21aa2-decisions.md) | darn | Code-Burler-Fix | neve | `A [1]` | 2d<br>2d |  |
| T13 | **Bench Sonnet 5.6 against Sonnet 5.5 on speed, quality and fan-out**<br>• Both models write and review one landed task from its base, on account B, at the same time as the Opus bench | [`model-bench-sonnet-5-6`](design-model-bench-sonnet-5-6.md) | darn · research | landing · Finalize | neve | `B [2]` | 48m<br>48m | claude |
| T14 | **Name the Bolt checkout lock's holder** | [`heddle-launch-la-followup-a3d1c9`](design-heddle-launch-la-followup-a3d1c9.md) | darn · solid | Darn-Write | neve | `B [2]` | 2d<br>2d | fsutil, heddle |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **loom remove-card leaves ranged, listed and table-cell card numbers wrong** | [`remove-card-ranged-references`](design-remove-card-ranged-references.md) | darn · light | T3 |  |  | 2d<br>2d | loom, parsers |
| T39 | **A beam's merge-in task reports an older merge commit as its landing and leaves the beam without the parent** | [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md) | darn · solid | T5<br>T3 |  |  | 2d<br>2d | landing, dobby |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Farm faults fail gate runs as if the tree were wrong: cache damage, low space, build skew, unrun landing gate**<br>• Class farm-side faults as infrastructure faults, retried on the farm and never handed to a fixer | [`farm-faults-are-infra-faults`](design-farm-faults-are-infra-faults.md) | darn | T3<br>T39 |  |  | 2d<br>2d | farm, gate, landing |
| T6 | **Close a beam whose pull request is merged without a merge-in, and finalize it on its own** | [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md) | darn · solid | T39 |  |  | 2d<br>2d | landing, dobby |

## Layer C (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land alone, and hold the landing lock through a farm outage**<br>• Close the two gaps landing-batch-keeps-place left that make waiting runs gate again | [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md) | darn | T3<br>T39<br>T2 |  |  | 2d<br>2d | landing, gate, loom |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | T3<br>T2 |  |  | 2d<br>2d | gate, loom, dotnet |
| T9 | **Gate peer start and the boot unit on an accepted hub** | [`machine-start-fa-followup-a9db22`](design-machine-start-fa-followup-a9db22.md) | darn · light | T2 |  |  | 2d<br>2d | farm |
| T15 | **Recover a stalled hosted pusher inside the dobby** | [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md) | darn · solid | T12<br>T11<br>T5<br>T3<br>T39<br>T6 |  |  | 2d<br>2d | dobby, fabric |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T3<br>T2<br>T4 |  |  | 2d<br>2d | gate, webster |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Operator step for dobby-pass-wave-c21aa2-decisions, asked in question #10610** | [`step-dobby-pass-wave-c2-73038ac1`](design-step-dobby-pass-wave-c2-73038ac1.md) |  | 2d<br>2d |  |

## Bugs (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **decision rule takes a call for changed work when the run stands at Describe, which can change nothing** | [`decision-rule-at-describe`](design-decision-rule-at-describe.md) |  | 13m<br>13m | loom, orch |
| B2 |  | **The price table lacks Opus 5.6 and Sonnet 5.6, and has the Sonnet 5.5 cache read wrong** | [`price-table-lacks-5-6`](design-price-table-lacks-5-6.md) |  | 13m<br>13m | claude, shuttle |
| B3 |  | **A terminal stays on the empty shell window while its session has a live agent** | [`viewer-left-on-empty-shell`](design-viewer-left-on-empty-shell.md) |  | 12m<br>12m | reed, shuttle |
| B4 |  | **Webster records no session span, and a resumed session's span starts at its resume** | [`session-span-gaps`](design-session-span-gaps.md) |  | 12m<br>12m | webster, shuttle |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>7d | codex, shuttle |
| E2 |  | **A paused run gets its window back after a restart, marked paused, with no agent started** | [`paused-run-window-after-restart`](design-paused-run-window-after-restart.md) |  | 12m<br>12m | reed, tender |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | `parked` **Faster forwarded commits and reads through the git shim**<br>• **Parked**: Operator parked it: the shim's cost is a few seconds per run, not a priority now<br>• Cut the tenter start per forwarded git write, and the lym binary start per read call | [`gitshim-commit-speed`](design-gitshim-commit-speed.md) |  | 2d<br>2d | git, shuttle |
