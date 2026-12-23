# P0 Root: entries under no project

Rendered 2026-12-23 14:49 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Switch the language presets and hub configs to the new scribe skill names**<br>• Name <language>-code in place of <language>-comments, drop the -build skills, and cut the test-economy text to what only lym has | [`scribe-skill-switch`](design-scribe-skill-switch.md) | darn · light | landing · Finalize | neve | `B [2]` | 5h<br>5h | profiles, reconcile, stencil, docs |
| T9 | **The farm window on Windows is blank, and closing it can stop the farm**<br>• Show the farm state in the one window that holds WSL up, and say that closing it stops the farm | [`farm-window-says-nothing`](design-farm-window-says-nothing.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 53m<br>47m | farm |
| T11 | **Show the full hub name on the desktop shortcuts**<br>• A hub shortcut reads lym: loomyard in place of lym: ly | [`launcher-full-names`](design-launcher-full-names.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 56m<br>56m | desktop, dobby |
| T13 | **Show live agents and paused runs in their windows, and set the reminder switch of scribe**<br>• No terminal left on an empty shell, paused runs get their window back after a restart, and launched sessions silence the reminder of scribe | [`session-windows-and-env`](design-session-windows-and-env.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 1d<br>1d | reed, shuttle, tender, claude |
| T14 | **Name the Bolt checkout lock's holder** | [`heddle-launch-la-followup-a3d1c9`](design-heddle-launch-la-followup-a3d1c9.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 3d<br>3d | fsutil, heddle |
| T39 | **A beam's merge-in task reports an older merge commit as its landing and leaves the beam without the parent** | [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 3d<br>3d | landing, dobby |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Farm faults fail gate runs as if the tree were wrong: cache damage, low space, build skew, unrun landing gate**<br>• Class farm-side faults as infrastructure faults, retried on the farm and never handed to a fixer | [`farm-faults-are-infra-faults`](design-farm-faults-are-infra-faults.md) | darn | T39 |  |  | 3d<br>3d | farm, gate, landing |
| T6 | **Close a beam whose pull request is merged without a merge-in, and finalize it on its own** | [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md) | darn · solid | T39 |  |  | 3d<br>3d | landing, dobby |
| T12 | `parked` **lym rewrite: settings, dividing a repository into areas and blocks, the pilot approval, next and lead**<br>• **Parked**: parked by the operator, 2026-12-23: not to start until the operator lifts it | [`rewrite-divide`](design-rewrite-divide.md)<br>[Sketch](decision-rewrite-divide.md) | arras · light | T3 |  |  | 5m<br>5m | config, stencil, shuttle |

## Layer B (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land alone, and hold the landing lock through a farm outage**<br>• Close the two gaps landing-batch-keeps-place left that make waiting runs gate again | [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md) | darn | T39<br>T2 |  |  | 3d<br>3d | landing, gate, loom |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | T2 |  |  | 3d<br>3d | gate, loom, dotnet |
| T15 | **Recover a stalled hosted pusher inside the dobby** | [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md) | darn · solid | T39<br>T6 |  |  | 3d<br>23h | dobby, fabric |
| T21 | `parked` **lym rewrite settle: check a worker's block, commit or put it back, and measure it**<br>• **Parked**: parked by the operator, 2026-12-23: not to start until the operator lifts it | [`rewrite-settle`](design-rewrite-settle.md)<br>[Sketch](decision-rewrite-settle.md) | darn · light | T12<br>T39<br>T13<br>T14 |  |  | 5m<br>5m | fabric, git, shuttle, claude |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T2<br>T4 |  |  | 3d<br>56m | gate, webster |
| T34 | `parked` **Check each rewrite worker's model, effort and skills, and prove that only comments changed**<br>• **Parked**: parked by the operator, 2026-12-23: not to start until the operator lifts it | [`rewrite-worker-checks`](design-rewrite-worker-checks.md)<br>[Sketch](decision-rewrite-worker-checks.md) | darn · light | T21 |  |  | 5m<br>5m | shuttle, claude, codex, process, stencil |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T35 | `parked` **lym rewrite: spot checks of an area, redo, and taking in the parent's changes**<br>• **Parked**: parked by the operator, 2026-12-23: not to start until the operator lifts it | [`rewrite-spot-checks`](design-rewrite-spot-checks.md)<br>[Sketch](decision-rewrite-spot-checks.md) | darn · light | T34 |  |  | 5m<br>5m | fabric, stencil |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T36 | `parked` **lym rewrite file and finish: file the task, print the coordinator's spec, restart a lead and close the rewrite**<br>• **Parked**: parked by the operator, 2026-12-23: not to start until the operator lifts it | [`rewrite-file-finish`](design-rewrite-file-finish.md)<br>[Sketch](decision-rewrite-file-finish.md) | darn · light | T35 |  |  | 5m<br>5m | loom, docs, stencil, pattern, heddle |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Name the scribe Rust skills in the Rust preset**<br>• Scribe now ships rust-code and rust-testing, and the Rust preset names no skills | [`rust-preset-skills`](design-rust-preset-skills.md) | darn · light | T3<br>T5<br>T28<br>T29<br>T30<br>T31 |  |  | 49m<br>15m | profiles, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | `draft` **Flag comment blocks that are too long or name another package**<br>• Two new findings in lym loom lint-comments, so comments that go stale are stopped before they land | [`lint-comment-length-and-names`](design-lint-comment-length-and-names.md) | darn · solid | `scr:T1` |  |  | 16m<br>14m | lint |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 20m<br>20m | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>19h | codex, shuttle |
