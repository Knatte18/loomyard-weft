# P0 Root: entries under no project

Rendered 2026-12-23 15:31 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Farm faults fail gate runs as if the tree were wrong: cache damage, low space, build skew, unrun landing gate**<br>• Class farm-side faults as infrastructure faults, retried on the farm and never handed to a fixer | [`farm-faults-are-infra-faults`](design-farm-faults-are-infra-faults.md) | darn | Darn-Write | neve | `B [2]` | 3d<br>3d | farm, gate, landing |
| T3 | **Keep nothing twice across a compact, and call the orch file the handoff**<br>• The text after /compact leaves out old messages and what the handoff, role file, heddle and board hold; every shipped text says handoff in place of orch note. | [`compact-keeps-nothing-twice`](design-compact-keeps-nothing-twice.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 20m<br>20m | orch, stencil |
| T6 | **Close a beam whose pull request is merged without a merge-in, and finalize it on its own** | [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md) | darn · solid | Darn-Write | neve | `B [2]` | 3d<br>3d | landing, dobby |
| T7 | **Build lym rewrite: a small tool that files, divides and checks a rewrite of a repository text**<br>• Three commands, new, divide and check, at most 1,500 lines with tests; everything else is instructions to the coordinator | [`rewrite-command`](design-rewrite-command.md) | darn · light | Code-Bouncer | neve | `B [2]` | 31m<br>31m | loom, shuttle, docs |
| T14 | **Name the Bolt checkout lock's holder** | [`heddle-launch-la-followup-a3d1c9`](design-heddle-launch-la-followup-a3d1c9.md) | darn · solid | landing · Finalize | neve | `B [2]` | 3d<br>3d | fsutil, heddle |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Retro of 17 landed runs up to 2026-12-23T15:31:09Z**<br>• Audit the runs from their records and transcripts, and propose fixes, most severe first<br>• `darn: writer opus` | [`retro-20261223-153109`](design-retro-20261223-153109.md) | darn · research |  | 1 |  | 0m<br>0m |  |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land alone, and hold the landing lock through a farm outage**<br>• Close the two gaps landing-batch-keeps-place left that make waiting runs gate again | [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md) | darn | T2 |  |  | 3d<br>3d | landing, gate, loom |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | T2 |  |  | 3d<br>3d | gate, loom, dotnet |
| T15 | **Recover a stalled hosted pusher inside the dobby** | [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md) | darn · solid | T6 |  |  | 3d<br>1d | dobby, fabric |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T2<br>T4<br>T9 |  |  | 3d<br>0m | gate, webster |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Name the scribe Rust skills in the Rust preset**<br>• Scribe now ships rust-code and rust-testing, and the Rust preset names no skills | [`rust-preset-skills`](design-rust-preset-skills.md) | darn · light | T5<br>T28<br>T29<br>T30<br>T31 |  |  | 1h<br>57m | profiles, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | `draft` **Flag comment blocks that are too long or name another package**<br>• Two new findings in lym loom lint-comments, so comments that go stale are stopped before they land | [`lint-comment-length-and-names`](design-lint-comment-length-and-names.md) | darn · solid |  |  |  | 58m<br>57m | lint |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 1h<br>1h | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>20h | codex, shuttle |
