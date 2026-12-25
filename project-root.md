# P0 Root: entries under no project

Rendered 2026-12-25 15:33 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Make the gatecli farm tests faster and fix a race in the shedverbs test**<br>• Fill the test farms toolchain directory in advance, and wait for the loop to end before the pid check | [`farm-pair-watch-limit-decisions`](design-farm-pair-watch-limit-decisions.md) | darn · light | landing · Finalize | neve | `A [1]` | 4h<br>4h | gate, testkit |

## Operator steps (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2d<br>3h | farm |
| U2 |  | **On Septim: turn the machine on and start the farm**<br>• The landing of farm-pair-watch-limit-decisions waits for the farm, and Septim is off the network | [`septim-start-farm`](design-septim-start-farm.md) |  | 0m<br>0m | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1d | codex, shuttle |
