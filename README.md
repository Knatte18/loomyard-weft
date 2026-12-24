# Board

Rendered 2026-12-24 22:16 UTC; every age below is as of then.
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
| Re-login | `A [1]` 5d 21h left, until Dec 30 19:48 UTC; `B [2]` 3d 11h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 9d · Owner `neve`

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **Find a Windows farm machine by name on the local network**<br>• A machine that runs lym in WSL neither announces itself nor hears others, so a join there needs an address | [`wsl-lan-announce`](design-wsl-lan-announce.md) | darn · solid | T11 |  |  | 8h<br>5m | farm |

## [P2 Rewrite the comments and docs of the repository, two runs at a time](project-comment-rewrite.md) (3)

[`comment-rewrite`](design-comment-rewrite.md) · Age 7h · Owner `neve`

Six parts for the source comments, then the doc files; one run at a time on each account

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Rewrite the comments of the repository: plans, gate slots, git, the orch and internal packages a to l**<br>• Every comment on Sonnet in one shot, with no reader or reviewer afterwards<br>• `beam: land_notice on` | [`rewrite-part-5`](design-rewrite-part-5.md) | sampler | T3 |  |  | 7h<br>5m |  |
| T11 | **Rewrite the comments of the repository: internal packages l to z, lymnet, commands and tools**<br>• Every comment on Sonnet in one shot, with no reader or reviewer afterwards<br>• `beam: land_notice on` | [`rewrite-part-7`](design-rewrite-part-7.md) | sampler | T2 |  |  | 7h<br>2m |  |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Rewrite the doc files, the last part of the repository rewrite**<br>• The doc round, and two small packages the parts leave out; its body holds the table of what is rewritten<br>• `beam: land_notice on` | [`repo-rewrite-scribe`](design-repo-rewrite-scribe.md) | sampler | T2<br>T3<br>T9<br>T11<br>T5<br>T1 |  |  | 8h<br>2m | docs |

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (0)

`unattended-nights` · Age 7d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (0)

[`test-cut`](design-test-cut.md) · Age 5d · Owner `neve`

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send to Slack only what needs the operator and can be answered in text**<br>• Third halts, stalls and splits go to the orch, steps at the machine stay on the board, and away survives Remote Control | [`slack-only-answerable`](design-slack-only-answerable.md) | darn · solid | starting · Open-Window | neve |  | 12h<br>2m | slack, dobby, orch, stencil |
| T2 | **Rewrite the comments of the repository, part 3: shuttle and reed**<br>• Every comment on Sonnet, each changed one read against the code; part 3 of 8<br>• `sampler: code_review false` | [`rewrite-part-3`](design-rewrite-part-3.md) | sampler | Sampler-Session | neve | `A [1]` | 7h<br>7h |  |
| T3 | **Rewrite the comments of the repository, part 4: fabric and the sheds**<br>• Every comment on Sonnet, each changed one read against the code; part 4 of 8<br>• `sampler: code_review false` | [`rewrite-part-4`](design-rewrite-part-4.md) | sampler | landing · Finalize | neve | `B [2]` | 7h<br>7h |  |
| T5 | **A rewrite commits broken layout, and its leads copy every prompt out**<br>• The check misses broken layout; leads copy whole prompts out, and the coordinator checks and corrects by itself | [`rewrite-check-layout`](design-rewrite-check-layout.md) | darn · solid | landing · Finalize | neve | `A [1]` | 8h<br>7h | tools |
| T13 | **Setting a task back to draft answers ok while its run has already started**<br>• The dobby starts a run seconds before the board shows it, and a draft set in that gap is written over | [`draft-after-start`](design-draft-after-start.md) | darn · solid | landing · Finalize | neve | `A [1]` | 7h<br>7h | board, dobby, batten |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 1d<br>1d | farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1d | codex, shuttle |
| E2 |  | **Decision for slack-only-answerable: what goes to Slack**<br>• The operator's settled list of what is posted to Slack and what is not | [`slack-decision`](design-slack-decision.md) |  | 0m<br>0m | slack |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Let a project cap how many of its tasks run at once**<br>• beam.max_runs counts a whole worktree; a heavy project needs a lower limit of its own | [`project-max-runs`](design-project-max-runs.md) |  | 7h<br>7h | board, dobby |
