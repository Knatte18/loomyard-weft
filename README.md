# Board

Rendered 2026-12-24 14:59 UTC; every age below is as of then.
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
| Re-login | `A [1]` 6d 4h left, until Dec 30 19:48 UTC; `B [2]` 3d 18h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 8d · Owner `neve`

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **Find a Windows farm machine by name on the local network**<br>• A machine that runs lym in WSL neither announces itself nor hears others, so a join there needs an address | [`wsl-lan-announce`](design-wsl-lan-announce.md) | darn · solid | T8<br>T12 |  |  | 1h<br>15m | farm |

## [P2 Rewrite the comments and docs of the repository, two runs at a time](project-comment-rewrite.md) (5)

[`comment-rewrite`](design-comment-rewrite.md) · Age 3m · Owner `neve`

Eight parts for the source comments, then the doc files

### Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **Rewrite the doc files, the last part of the repository rewrite**<br>• The doc round, and two small packages the parts leave out; its body holds the table of what is rewritten<br>• `sampler: code_review false` | [`repo-rewrite-scribe`](design-repo-rewrite-scribe.md) | sampler | T8<br>T1<br>T2<br>T3<br>T9<br>T10<br>T11<br>T12<br>T5<br>T6 |  |  | 52m<br>2m | docs |
| T9 | `draft` `parked` **Rewrite the comments of the repository, part 5: plans, gate slots, git and the orch**<br>• **Parked**: the orch lifts it when the part before it has landed and its account is free (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 5 of 8<br>• `beam: land_notice on` | [`rewrite-part-5`](design-rewrite-part-5.md) | sampler | T2 |  |  | 17m<br>2m |  |
| T10 | `draft` `parked` **Rewrite the comments of the repository, part 6: the other internal packages, a to l**<br>• **Parked**: the orch lifts it when the part before it has landed and its account is free (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 6 of 8<br>• `beam: land_notice on` | [`rewrite-part-6`](design-rewrite-part-6.md) | sampler | T3 |  |  | 17m<br>2m |  |
| T11 | `draft` `parked` **Rewrite the comments of the repository, part 7: the other internal packages, l to z**<br>• **Parked**: the orch lifts it when the part before it has landed and its account is free (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 7 of 8<br>• `beam: land_notice on` | [`rewrite-part-7`](design-rewrite-part-7.md) | sampler | T9 |  |  | 17m<br>2m |  |
| T12 | `draft` `parked` **Rewrite the comments of the repository, part 8: lymnet, commands and tools**<br>• **Parked**: the orch lifts it when the part before it has landed and its account is free (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 8 of 8<br>• `beam: land_notice on` | [`rewrite-part-8`](design-rewrite-part-8.md) | sampler | T10 |  |  | 17m<br>2m |  |

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (0)

`unattended-nights` · Age 7d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (0)

[`test-cut`](design-test-cut.md) · Age 5d · Owner `neve`

## [P0 Root: entries under no project](project-root.md) (11)

Owner `neve`

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Rewrite the comments of the repository, part 2: loom, dobby, batten and landing**<br>• Every comment on Sonnet, each changed one read against the code; part 2 of 8<br>• `sampler: code_review false` | [`rewrite-part-2`](design-rewrite-part-2.md) | sampler | Sampler-Session | neve | `B [2]` | 17m<br>16m |  |
| T2 | **Rewrite the comments of the repository, part 3: shuttle and reed**<br>• Every comment on Sonnet, each changed one read against the code; part 3 of 8<br>• `sampler: code_review false` | [`rewrite-part-3`](design-rewrite-part-3.md) | sampler | Sampler-Session | neve | `A [1]` | 17m<br>16m |  |
| T3 | **Rewrite the comments of the repository, part 4: fabric and the sheds**<br>• Every comment on Sonnet, each changed one read against the code; part 4 of 8<br>• `sampler: code_review false` | [`rewrite-part-4`](design-rewrite-part-4.md) | sampler | Sampler-Session | neve | `B [2]` | 17m<br>16m |  |
| T8 | **Rewrite the comments of eight packages, the first part of the repository**<br>• Gate, board, creel, Slack, report and drift packages; every changed comment is read against the code<br>• `sampler: code_review false` | [`rewrite-part-1`](design-rewrite-part-1.md) | sampler | Sampler-Session | neve | `B [2]` | 50m<br>49m |  |
| T13 | **Setting a task back to draft answers ok while its run has already started**<br>• The dobby starts a run seconds before the board shows it, and a draft set in that gap is written over | [`draft-after-start`](design-draft-after-start.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 10m<br>9m | board, dobby, batten |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A rewrite commits broken layout, and its leads copy every prompt out**<br>• The check misses broken layout; leads copy whole prompts out, and the coordinator checks and corrects by itself | [`rewrite-check-layout`](design-rewrite-check-layout.md) | darn · solid | T8 |  |  | 1h<br>29m | tools |
| T6 | **Check the comments the second rewrite pilot found the code may contradict**<br>• About 50 comments in four packages, most unverified; correct the false ones | [`pilot-comment-contradictions`](design-pilot-comment-contradictions.md) | darn · light | T8 |  |  | 1h<br>50m | weaver, desktop, parsers, fsutil |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 1d<br>21h | farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>20h | codex, shuttle |
| E4 |  | `parked` **Send to Slack only what needs the operator and can be answered in text**<br>• **Parked**: the operator asked to park it (operator, 2026-12-24)<br>• Third halts, stalls and splits go to the orch, steps at the machine stay on the board, and away survives Remote Control | [`slack-only-answerable`](design-slack-only-answerable.md) |  | 5h<br>3h | slack, dobby, orch, stencil |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Let a project cap how many of its tasks run at once**<br>• beam.max_runs counts a whole worktree; a heavy project needs a lower limit of its own | [`project-max-runs`](design-project-max-runs.md) |  | 2m<br>2m | board, dobby |
