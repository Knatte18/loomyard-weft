# P0 Root: entries under no project

Rendered 2026-12-23 16:28 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Farm faults fail gate runs as if the tree were wrong: cache damage, low space, build skew, unrun landing gate**<br>• Class farm-side faults as infrastructure faults, retried on the farm and never handed to a fixer | [`farm-faults-are-infra-faults`](design-farm-faults-are-infra-faults.md) | darn | Code-Burler-Review | neve | `A [1]` | 3d<br>3d | farm, gate, landing |
| T7 | **Build lym rewrite: a small tool that files, divides and checks a rewrite of a repository text**<br>• Three commands, new, divide and check, at most 1,500 lines with tests; everything else is instructions to the coordinator | [`rewrite-command`](design-rewrite-command.md) | darn · light | Describe | neve | `A [1]` | 1h<br>1h | loom, shuttle, docs |
| T15 | **Recover a stalled hosted pusher inside the dobby** | [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md) | darn · solid | Darn-Write | neve | `A [1]` | 3d<br>1d | dobby, fabric |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Run the release gate before a deploy installs anything**<br>• A deploy installs lym first and tests it after, so a red release gate leaves this machine on an unsigned lym that the farm refuses. Test first, then install and sign. | [`deploy-gate-before-install`](design-deploy-gate-before-install.md) | darn · light |  | 1 |  | 0m<br>0m | deploy, gate, farm |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land alone, and hold the landing lock through a farm outage**<br>• Close the two gaps landing-batch-keeps-place left that make waiting runs gate again | [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md) | darn | T2 |  |  | 3d<br>43m | landing, gate, loom |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | T2 |  |  | 3d<br>3d | gate, loom, dotnet |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Refuse the push of a task branch that adds a secret file**<br>• Only planned batches and lym own commits are checked for secret files; darn writers and fixers commit and push unchecked. | [`secret-files-in-code-commits`](design-secret-files-in-code-commits.md) | darn · solid | T9<br>T15<br>T19<br>T20<br>T23 |  |  | 36m<br>35m | fabric |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T2<br>T4<br>T9 |  |  | 3d<br>56m | gate, webster |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Name the scribe Rust skills in the Rust preset**<br>• Scribe now ships rust-code and rust-testing, and the Rust preset names no skills | [`rust-preset-skills`](design-rust-preset-skills.md) | darn · light | T5<br>T28<br>T29<br>T30<br>T31 |  |  | 2h<br>1h | profiles, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | `draft` **Flag comment blocks that are too long or name another package**<br>• Two new findings in lym loom lint-comments, so comments that go stale are stopped before they land | [`lint-comment-length-and-names`](design-lint-comment-length-and-names.md) | darn · solid |  |  |  | 1h<br>1h | lint |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 1h<br>1h | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>21h | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide on the findings of the test cut fault study**<br>• Two additions to D2 before the next test cut, and test rows for gaps the study found. | [`test-cut-fault-study-decisions`](design-test-cut-fault-study-decisions.md) |  | 42m<br>42m |  |
