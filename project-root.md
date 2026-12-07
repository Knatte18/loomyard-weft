# P0 Root: entries under no project

Rendered 2026-12-07 16:16 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Typing through reed and tmux 3.6 lags on Ubuntu 26** | [`reed-typing-lag`](design-reed-typing-lag.md) | darn · research | Darn-Write | neve | `A [1]` | 2h<br>2h | reed |
| T4 | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) | darn · light | landing · Finalize | neve | `B [2]` | 8h<br>8h | farm, gate |
| T6 | **Under autonomy a raddle proposal waits for its parent's approval** | [`raddle-parent-approval`](design-raddle-parent-approval.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 30m<br>30m | loom |
| T8 | **TestGateRedFirst_Dotnet fails on an Internal CLR error in the fixture build**<br>• Upkeep tier1: the base build exited 134 before any test ran | [`redfirst-dotnet-clr-crash`](design-redfirst-dotnet-clr-crash.md) | darn · light | starting · Worktree-Create | neve |  | 46m<br>46m | gate, dotnet |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **lym reads /proc/<n>/cgroup millions of times, the creel daemon most** | [`proc-cgroup-reads`](design-proc-cgroup-reads.md) | darn · light |  | 1 |  | 30m<br>30m | creel |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **An area Claude session gets its own state home without moving lym state** | [`area-claude-state-home`](design-area-claude-state-home.md) | darn · light | T2 |  |  | 25m<br>25m | reed |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1d<br>21m | codex, claude |
