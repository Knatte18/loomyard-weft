# Board

Rendered 2026-12-25 10:56 UTC; every age below is as of then.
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
| Re-login | `A [1]` 5d 8h left, until Dec 30 19:48 UTC; `B [2]` 2d 22h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 9d · Owner `neve`

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **Find a Windows farm machine by name on the local network**<br>• A machine that runs lym in WSL neither announces itself nor hears others, so a join there needs an address | [`wsl-lan-announce`](design-wsl-lan-announce.md) | darn · solid |  |  |  | 21h<br>12h | farm |

## [P2 Rewrite the comments and docs of the repository, two runs at a time](project-comment-rewrite.md) (0)

[`comment-rewrite`](design-comment-rewrite.md) · Age 19h · Owner `neve`

Six comment parts and two doc parts; one run at a time on each account

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (1)

`unattended-nights` · Age 8d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Measure the gate times on Septim with its new CPU**<br>• Compare landing gates on the 9950X3D with the recorded ones on the 9800X3D, same trees | [`farm-new-cpu-gate-times`](design-farm-new-cpu-gate-times.md) | darn · research | Drift-Verify | neve | `B [2]` | 27m<br>27m | farm, gate |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (0)

[`test-cut`](design-test-cut.md) · Age 5d · Owner `neve`

## [P0 Root: entries under no project](project-root.md) (4)

Owner `neve`

### Operator steps (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 1d<br>1d | farm |
| U2 |  | **Operator step for farm-new-cpu-gate-times, asked in question #11566** | [`step-farm-new-cpu-gate-45e14ae7`](design-step-farm-new-cpu-gate-45e14ae7.md) |  | 21m<br>21m |  |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1d | codex, shuttle |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide what follows the gate times on the new CPU**<br>• Gates are 22 and 35 % faster at 16 threads; the thread limit, gatecli and the slot count need a decision | [`farm-new-cpu-ga-cab072-decisions`](design-farm-new-cpu-ga-cab072-decisions.md) | T1 |  | 1m<br>1m | farm, gate |
