# P0 Root: entries under no project

Rendered 2026-12-07 17:25 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **TestGateRedFirst_Dotnet fails on an Internal CLR error in the fixture build**<br>• Upkeep tier1: the base build exited 134 before any test ran | [`redfirst-dotnet-clr-crash`](design-redfirst-dotnet-clr-crash.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 1h<br>1h | gate, dotnet |
| T10 | **lym reads /proc/<n>/cgroup millions of times, the creel daemon most** | [`proc-cgroup-reads`](design-proc-cgroup-reads.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | creel |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **An area Claude session gets its own state home without moving lym state** | [`area-claude-state-home`](design-area-claude-state-home.md) | darn · light | T2 |  |  | 1h<br>2m | reed |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1d<br>1h | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Shells killed in runs leave core dumps the desktop crash handler processes** | [`test-dash-core-dumps`](design-test-dash-core-dumps.md) |  | 45m<br>45m | gate |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Keep per-call test counts in lym gate report** | [`gate-report-test-counts`](design-gate-report-test-counts.md) |  | 13m<br>13m | gate |
| E3 |  | **Take the area kernel out of lym and call tenter** | [`area-to-tenter`](design-area-to-tenter.md) |  | 2m<br>0m | reed |
