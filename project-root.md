# P0 Root: entries under no project

Rendered 2026-12-25 11:12 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 1d<br>1d | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1d | codex, shuttle |

## Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide what follows the gate times on the new CPU**<br>• The time internal/gatecli takes and the slot count need a decision once 32 threads are measured | [`farm-new-cpu-ga-cab072-decisions`](design-farm-new-cpu-ga-cab072-decisions.md) | T2 |  | 18m<br>15m | farm, gate |
| F2 |  | **Decide what follows the gate times at 32 threads**<br>• Two gates at once failed on Septim at 32 threads, probably on the file watch limit; also the slot count and internal/gatecli | [`farm-32-threads-632a75-decisions`](design-farm-32-threads-632a75-decisions.md) | T2 |  | 0m<br>0m | farm, gate |
