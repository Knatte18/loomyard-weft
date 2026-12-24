# Board

Rendered 2026-12-24 23:18 UTC; every age below is as of then.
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
| Re-login | `A [1]` 5d 20h left, until Dec 30 19:48 UTC; `B [2]` 3d 10h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 9d · Owner `neve`

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **Find a Windows farm machine by name on the local network**<br>• A machine that runs lym in WSL neither announces itself nor hears others, so a join there needs an address | [`wsl-lan-announce`](design-wsl-lan-announce.md) | darn · solid |  |  |  | 9h<br>1h | farm |

## [P2 Rewrite the comments and docs of the repository, two runs at a time](project-comment-rewrite.md) (2)

[`comment-rewrite`](design-comment-rewrite.md) · Age 8h · Owner `neve`

Six comment parts and two doc parts; one run at a time on each account

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Rewrite docs/overview.md and the comments of the last four packages**<br>• The overview and four packages on Sonnet in one shot, on account A after rewrite-part-7<br>• `beam: land_notice on` | [`repo-rewrite-scribe`](design-repo-rewrite-scribe.md) | sampler |  | 1 |  | 9h<br>0m | docs |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Check the doc claims the code contradicts, and correct the docs**<br>• About 200 claims the doc rewrite reported, checked against the code; the old logging inventory goes | [`docs-claims-check`](design-docs-claims-check.md) | darn · light | T7 |  |  | 5m<br>0m | docs |

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (0)

`unattended-nights` · Age 7d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (0)

[`test-cut`](design-test-cut.md) · Age 5d · Owner `neve`

## [P0 Root: entries under no project](project-root.md) (5)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send to Slack only what needs the operator and can be answered in text**<br>• Third halts, stalls and splits go to the orch, steps at the machine stay on the board, and away survives Remote Control | [`slack-only-answerable`](design-slack-only-answerable.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 13h<br>1h | slack, dobby, orch, stencil |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Give profile solid two Code-Review rounds on darn and sampler, and wide three**<br>• On darn and sampler, solid and wide review no more than light today; climb by one round per profile again | [`solid-review-rounds`](design-solid-review-rounds.md) | darn · light |  | 2 |  | 0m<br>0m | config, loom |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Rename the autonomy levels to off and on in code and config, with full auto for on while away**<br>• halts becomes off and full becomes on everywhere, stored config is moved over, and full auto means on while the operator is away | [`auto-mode-names`](design-auto-mode-names.md) | darn · solid | T1<br>T7<br>T2<br>T6 |  |  | 56m<br>0m | heddle, orch |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 1d<br>1d | farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1d | codex, shuttle |
